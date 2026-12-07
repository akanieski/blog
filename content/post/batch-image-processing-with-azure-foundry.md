+++
author = "Andrew Kanieski"
title = "Batch Image Processing and Callbacks with Azure Foundry"
date = "2026-12-07"
description = "Process images using your existing Azure Foundry models, with durable queues, rate-limit retries, and signed per-image callbacks."
tags = [
    "azure",
    "ai",
    "azure foundry",
    "azure container apps",
    "python"
]
+++

Generating an image from a prompt is fairly straightforward. Send a request to your model in Azure Foundry, wait for the response, and save the image.

But what if you need to process a few thousand images? Perhaps you have a product catalog that needs consistent backgrounds, or a collection of photos that all need the same edit. The models are already deployed. Now you need a manageable way to feed work into them.

You could send all the requests at once, but that does not make the deployment's quota any larger. It usually just gives you more `429` responses.

And what happens when an image fails? Or the application restarts halfway through? Does the application really need to keep an HTTP request open while it waits?

What if we could submit a batch, let a worker process it as capacity becomes available, and have the results sent back to our application?

That is the idea behind [ai-batch-image-api](https://github.com/akanieski/ai-batch-image-api): a small service that adds durable batching and per-image callbacks around synchronous Foundry image endpoints.

## A queue between your application and Foundry

The solution separates accepting work from processing it.

A FastAPI application accepts a batch of image jobs, stores their inputs, and returns `202 Accepted` with a batch ID. A separate worker takes those jobs from a queue and calls the configured Foundry deployment. Each image gets its own status, result, and optional callback.

Both applications run in Azure Container Apps. Azure Storage provides the durable pieces: Blob storage for images, Table storage for status, and a Storage Queue containing job identifiers. Image bytes stay out of queue messages.

For the `items`-based workflow we will use here, each image job gets its own queue message. That allows several jobs to run concurrently, within the configured worker limits.

Container Apps uses a KEDA queue scale rule to add workers as work builds up. When the queue is empty, the workers can scale to zero. The API stays available; its template keeps at least one replica running.

The useful part is not making the image model faster. It is letting the application hand off work without having to manage every retry itself.

### Working within the model's quota

When Foundry returns a rate-limit response, the worker makes the queue message available again after a delay. It honors numeric retry-delay headers when supplied, otherwise uses exponential backoff with jitter. Selected transient server errors and transport failures are retried as well.

A permanent failure, such as a rejected image request, becomes a failed item. Other jobs can continue.

Worker replicas multiplied by per-worker concurrency gives us a concurrency ceiling, not additional model quota. Tune these settings against the capacity actually assigned to your deployments. More workers can help keep available capacity busy, but beyond that point they just create more throttling.

The queue absorbs a burst. It does not remove the need to plan for how long that burst will take to drain.

## Getting started

The example follows the repository's [Entra-enabled implementation](https://github.com/akanieski/ai-batch-image-api/tree/c4263a7e729e4e48298beacbf841eea831d4906f). Use that version rather than the earlier shared-key example.

The API routes jobs through configured model aliases. The reference configuration includes `flash` for the MAI image provider and `sunburst` for the GPT image provider. The caller chooses an alias; the worker handles the endpoint and request format for that deployment.

If you already have Foundry models, the [configuration and Bicep templates](https://github.com/akanieski/ai-batch-image-api/tree/c4263a7e729e4e48298beacbf841eea831d4906f/infra) show how the aliases map to providers and deployment names. The supplied deployment script provisions a complete reference environment, including model deployments. Adapt that wiring if you want to reuse existing resources rather than create another set.

For the reference deployment you will need Azure CLI 2.60 or later, PowerShell 7 or later, resource deployment and role-assignment permissions, and model access and quota in your chosen region.

First configure the API and receiver registrations and permissions described below. Deploy the receiver before enabling its callback mapping. Then, from a checkout of that version, run the following in PowerShell, replacing the placeholders:

```powershell
az login

$env:IMAGE_CALLBACK_SECRET = [guid]::NewGuid().ToString()

.\infra\deploy.ps1 `
    -Subscription "<subscription-id>" `
    -ResourceGroup "rg-imgbatch-demo" `
    -Location "swedencentral" `
    -EntraTenantId "<tenant-id>" `
    -EntraAudience "<batch-api-app-client-id>" `
    -EntraAllowedUserIds @("<authorized-user-object-id>") `
    -CallbackOAuthTargets @{
        "https://<your-callback-host>/callbacks/images" = "api://<receiver-app-client-id>"
    } `
    -CallbackSigningSecret $env:IMAGE_CALLBACK_SECRET
```

The script creates the supporting infrastructure, builds the API and worker images in Azure Container Registry, then deploys the applications. It prints the API URL when it finishes.

The reference configuration uses `swedencentral`. Check [current model and region availability](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability) rather than assuming every subscription has access to the same deployments.

The API and worker use managed identities for Storage access, and the worker uses its managed identity to call Foundry. The templates disable Storage shared-key authentication and Foundry local-key authentication.

The REST API uses **Microsoft Entra access tokens**, not a shared API key. Configure a single-tenant API registration with v2 access tokens, the delegated `Batch.Access` scope, and the `Batch.Submit` application role. The repository's [Entra configuration helper](https://github.com/akanieski/ai-batch-image-api/blob/c4263a7e729e4e48298beacbf841eea831d4906f/infra/configure-entra.ps1) and [deployment instructions](https://github.com/akanieski/ai-batch-image-api/blob/c4263a7e729e4e48298beacbf841eea831d4906f/README.md#entra-authorization-and-migration) cover that setup; the placeholders above are its resulting tenant, API client ID, and permitted user object IDs.

Local user calls require both `Batch.Access` and an explicitly allowed user ID. Workload calls require an app-only token with the `Batch.Submit` role assigned to the caller's managed identity. This is an Entra application-role assignment, not a Storage or Azure resource RBAC assignment. Grant the appropriate delegated permission/consent to your local development client as well.

The callback receiver has its own single-tenant v2 Entra resource registration and `Callback.Deliver` application role. Include the `idtyp` optional access-token claim so app-only tokens identify themselves as `app`. Assign the role to the worker's managed identity, then configure the exact HTTPS callback URL and receiver audience in `-CallbackOAuthTargets`. The worker requests a token only for that fixed mapping; it never sends bearer tokens to arbitrary caller-supplied webhook URLs. The receiver below additionally checks the worker's object ID. This receiver registration, deployment, and role assignment are setup steps for your environment, not resources automatically created by the batch deployment script.

Keep the HMAC signing secret in secret configuration on both sender and receiver. It signs the raw callback body alongside Entra authentication; it is not a replacement for Entra. Unlisted external webhook destinations can still use HMAC interoperability, but they do not receive a managed-identity bearer token and cannot call this Entra-protected receiver.

## Receiving the results

Let's start with the callback. Our application needs an HTTPS endpoint that the worker can reach.

The service sends one terminal image result per callback attempt, not a notification for the entire batch. A batch-level `callback_url` supplies the default destination, and an individual item can specify its own `callback_url` to override it.

For a successful image, the JSON body looks like this:

```json
{
  "created": 1733328000,
  "data": [{"b64_json": "<base64-encoded PNG>"}]
}
```

Usage information is also included when available. For a failed image, the body contains an error instead:

```json
{
  "error": {
    "message": "The image request could not be completed.",
    "type": "image_generation_error",
    "param": null,
    "code": "image_generation_failed"
  }
}
```

Correlation travels in HTTP headers: `X-Batch-Id`, `X-Item-Id`, and `X-Image-Status` (`succeeded` or `failed`). If the caller supplied a `custom_id`, it is echoed in `X-Custom-Id`.

That keeps the body focused on the image response while still giving the application a way to associate it with the original work.

### Verify the callback before accepting it

When signing is enabled, the worker adds `X-Signature` with this format:

```text
t=<unix-timestamp>,v1=<HMAC-SHA256 hex digest>
```

The signed message is the timestamp, a period, and the **exact raw request body**. Do not parse and reserialize the JSON before checking the signature.

The batch service already persists job and callback status in Azure Storage. The receiver needs durable storage too; a database file inside its container would not survive replacement of that container.

For this example, use standard **Azure Table Storage for a small inbox record and Blob storage for the full callback body**. The success body contains a base64 image, which can easily exceed Table Storage's 64 KiB property and 1 MiB entity limits. Only metadata and a blob reference belong in the table.

A standard general-purpose v2 storage account is a cost-conscious fit here: storage and transactions are billed without keeping a database server running. Reuse an existing suitable account, including the batch solution's account if its security and retention policies fit. This is not a claim that it is the cheapest option for every workload.

Before starting the receiver, provision a private blob container named `image-callbacks` and a table named `imagecallbacks`. These are receiver resources, separate from the service's existing containers and job table. Give the receiver's managed identity **Storage Blob Data Contributor** on the container and **Storage Table Data Contributor** on the table (or the account where appropriately scoped). Creating resources and assigning these roles requires deployment permissions beyond the receiver's runtime access.

Below is a small FastAPI receiver. It verifies the Entra token and authorized worker, checks the body signature and timestamp, saves the body as an immutable blob, and then atomically inserts the inbox record. The `(batch_id, item_id)` key deduplicates delivery across replicas and restarts.

Save this as `src/api/receiver.py` in a checkout of the Entra-enabled example. It reuses the repository's `src/api/auth.py` token verifier instead of implementing another JWT validator. Deploy the receiver separately from the batch API, with its own audience and identity.

```python
import hashlib
import hmac
import os
import re
import time
from contextlib import asynccontextmanager

import httpx
from azure.core.exceptions import ResourceExistsError
from azure.data.tables.aio import TableClient
from azure.identity.aio import DefaultAzureCredential
from azure.storage.blob import ContentSettings
from azure.storage.blob.aio import BlobServiceClient
from fastapi import FastAPI, Header, HTTPException, Request, Response
from auth import Authenticator

secret = os.environ["IMAGE_CALLBACK_SECRET"].encode("utf-8")
if not secret:
    raise RuntimeError("IMAGE_CALLBACK_SECRET must not be empty")
account = os.environ["CALLBACK_STORAGE_ACCOUNT"]
container = os.environ.get("CALLBACK_CONTAINER", "image-callbacks")
table_name = os.environ.get("CALLBACK_TABLE", "imagecallbacks")
worker_oid = os.environ["CALLBACK_WORKER_OBJECT_ID"]


@asynccontextmanager
async def lifespan(app: FastAPI):
    verifier = Authenticator()
    verifier.validate_config()
    async with (
        httpx.AsyncClient(timeout=10) as http,
        DefaultAzureCredential(
            managed_identity_client_id=os.environ.get("AZURE_CLIENT_ID")
        ) as credential,
        BlobServiceClient(
            f"https://{account}.blob.core.windows.net", credential=credential
        ) as blobs,
        TableClient(
            f"https://{account}.table.core.windows.net",
            table_name=table_name, credential=credential,
        ) as table,
    ):
        verifier.http = http
        app.state.verifier = verifier
        app.state.blobs = blobs
        app.state.table = table
        yield


app = FastAPI(lifespan=lifespan)


def verify_signature(signature: str, raw: bytes) -> None:
    try:
        timestamp_part, digest_part = signature.split(",")
        timestamp_key, timestamp = timestamp_part.split("=", 1)
        digest_key, supplied = digest_part.split("=", 1)
        if not timestamp.isascii() or not timestamp.isdigit():
            raise ValueError("Invalid timestamp")
        issued_at = int(timestamp)
    except ValueError:
        raise HTTPException(401, "Invalid callback signature")

    if timestamp_key != "t" or digest_key != "v1":
        raise HTTPException(401, "Invalid callback signature")
    if abs(time.time() - issued_at) > 300:
        raise HTTPException(401, "Callback timestamp outside allowed window")

    expected = hmac.new(
        secret, timestamp.encode("ascii") + b"." + raw, hashlib.sha256
    ).hexdigest()
    if not hmac.compare_digest(expected.encode("ascii"), supplied.encode("utf-8")):
        raise HTTPException(401, "Invalid callback signature")


@app.post("/callbacks/images")
async def receive_image(
    request: Request,
    x_signature: str = Header(),
    x_batch_id: str = Header(),
    x_item_id: str = Header(),
    x_image_status: str = Header(),
    x_custom_id: str | None = Header(default=None),
    authorization: str = Header(),
):
    if not authorization.startswith("Bearer "):
        raise HTTPException(401, "Bearer token required")
    claims = await request.app.state.verifier.verify_token(authorization[7:])
    roles = claims.get("roles")
    if (
        claims.get("idtyp") != "app"
        or claims.get("scp")
        or not isinstance(roles, list)
        or "Callback.Deliver" not in roles
        or claims["oid"] != worker_oid
    ):
        raise HTTPException(403, "Worker is not authorized")

    raw = await request.body()
    verify_signature(x_signature, raw)
    if x_image_status not in {"succeeded", "failed"}:
        raise HTTPException(400, "Invalid image status")
    if not re.fullmatch(r"[0-9a-f]{32}", x_batch_id):
        raise HTTPException(400, "Invalid batch ID")
    if not re.fullmatch(r"[0-9]{4}", x_item_id):
        raise HTTPException(400, "Invalid item ID")
    if x_custom_id is not None and len(x_custom_id) > 200:
        raise HTTPException(400, "Invalid custom ID")

    digest = hashlib.sha256(raw).hexdigest()
    name = f"{x_batch_id}/{x_item_id}/{digest}.json"
    blob = request.app.state.blobs.get_blob_client(container, name)
    try:
        await blob.upload_blob(
            raw, overwrite=False,
            content_settings=ContentSettings(content_type="application/json"),
        )
    except ResourceExistsError:
        pass  # The identical, content-addressed body is already durable.

    entity = {
        "PartitionKey": x_batch_id,
        "RowKey": x_item_id,
        "CustomId": x_custom_id or "",
        "Status": x_image_status,
        "PayloadSha256": digest,
        "PayloadBlob": name,
    }
    table = request.app.state.table
    try:
        await table.create_entity(entity=entity)
    except ResourceExistsError:
        existing = await table.get_entity(x_batch_id, x_item_id)
        if any(existing[key] != entity[key] for key in entity):
            raise HTTPException(409, "Conflicting callback for this item")
    return Response(status_code=204)
```

Install the receiver dependencies and start it with:

```powershell
python -m pip install fastapi uvicorn httpx aiohttp azure-identity azure-data-tables azure-storage-blob "PyJWT[crypto]>=2.10,<3"
$env:AUTH_MODE = "entra"
$env:ENTRA_TENANT_ID = "<tenant-id>"
$env:ENTRA_AUDIENCE = "<receiver-app-client-id>"
$env:CALLBACK_WORKER_OBJECT_ID = "<worker-managed-identity-object-id>"
$env:CALLBACK_STORAGE_ACCOUNT = "<storage-account-name>"
$env:CALLBACK_CONTAINER = "image-callbacks"
$env:CALLBACK_TABLE = "imagecallbacks"
# For a user-assigned managed identity in Azure:
# $env:AZURE_CLIENT_ID = "<receiver-managed-identity-client-id>"
python -m uvicorn receiver:app --app-dir src/api --host 127.0.0.1 --port 8000
```

Set `IMAGE_CALLBACK_SECRET` to the same secret used by the sender, through your receiver's secret configuration. The verifier checks the signed token's issuer, tenant, audience, lifetime, and signing key before the receiver applies its app-role and worker-ID policy. It does not trust identity headers supplied by the caller.

Locally, `az login` supplies credentials for the receiver's outbound Storage calls; that identity needs the same Storage data roles. In Azure, enable the receiver's managed identity and configure `AZURE_CLIENT_ID` if using a user-assigned identity. No storage connection string or account key is needed. The worker's separate identity needs the receiver's `Callback.Deliver` role; the receiver's Storage roles do not grant inbound callback access.

The local address is useful for development, but the deployed worker cannot call your workstation's localhost. Host the receiver behind a reachable HTTPS endpoint. Its inbox now survives container recycle and scale-to-zero because both the body and record live in Azure Storage, not the container filesystem.

The ordering matters. The receiver returns `204` only after the blob and Table record are durable. A crash or failed Table write after uploading the blob leaves an unindexed body; retrying safely reuses that blob and retries the insert. Concurrent duplicate deliveries converge on the same immutable blob and a single Table record. A conflicting body or metadata for an existing item returns `409` rather than silently replacing it. Unexpected Storage errors remain failures so the sender can retry; an existing blob alone never counts as completed receipt.

This is not a cross-service transaction. Keep inbox blobs immutable, and retain them at least as long as their Table records and downstream processing require. Coordinate cleanup of both, including orphan blobs from failed or conflicting deliveries. Reusing the batch account does not automatically give this new container a suitable lifecycle policy.

The five-minute timestamp window is a receiver policy to limit replay; keep its clock synchronized. Each delivery attempt gets a fresh signature. The inbox key handles duplicate deliveries within that window.

**One important limitation:** the HMAC signature covers the timestamp and body, not the correlation headers. Entra restricts who can call this receiver, but it does not bind those headers to the body either. Validate correlation against expected work, and extend the signed contract if your trust model requires cryptographically bound identifiers.

After acceptance, a separate application task can discover inbox records in the table, download their `PayloadBlob` from the configured container, and decode `data[0].b64_json` for successful images or handle `error` for failures. Keeping that work outside the HTTP handler lets the endpoint acknowledge promptly. For downstream business actions, use an inbox/outbox or another idempotent processing strategy; deduplicating receipt alone does not make every later action exactly once.

## Submitting a batch

Now let's submit two product photos for the same background edit. Save them locally as `product-front.png` and `product-side.png`.

Set the API and callback addresses in your terminal:

```powershell
$env:IMAGE_BATCH_URL = "https://<your-api-app>.azurecontainerapps.io"
$env:IMAGE_CALLBACK_URL = "https://<your-callback-host>/callbacks/images"
```

Set the API's token scope separately from the receiver's audience:

```powershell
$env:IMAGE_BATCH_SCOPE = "api://<batch-api-app-client-id>/.default"
```

The following Python script sends the images as base64 strings. `DefaultAzureCredential` uses your signed-in Azure CLI identity for local development and the application's managed identity in Azure. Give that workload identity the API's `Batch.Submit` application role; if it uses a user-assigned identity, configure its client ID through `AZURE_CLIENT_ID`.

```python
import base64
import json
import os
from pathlib import Path

import httpx
from azure.identity import DefaultAzureCredential

api = os.environ["IMAGE_BATCH_URL"].rstrip("/")
callback_url = os.environ["IMAGE_CALLBACK_URL"]
items = []

for custom_id, filename in (
    ("product-front", "product-front.png"),
    ("product-side", "product-side.png"),
):
    items.append({
        "custom_id": custom_id,
        "prompt": (
            "Place the product on a plain white background. "
            "Preserve the product's shape, colors, and label."
        ),
        "images": [
            base64.b64encode(Path(filename).read_bytes()).decode("ascii")
        ],
    })

with DefaultAzureCredential() as credential, httpx.Client(
    base_url=api,
    timeout=120,
) as client:
    token = credential.get_token(os.environ["IMAGE_BATCH_SCOPE"])
    response = client.post("/v1/batches", headers={
        "Authorization": "Bearer " + token.token,
    }, json={
        "model": "flash",
        "operation": "edit",
        "callback_url": callback_url,
        "items": items,
    })
    response.raise_for_status()
    if response.status_code != 202:
        raise RuntimeError(f"Expected 202 Accepted, got {response.status_code}")
    batch = response.json()

Path("submitted-image-batch.json").write_text(
    json.dumps(batch, indent=2), encoding="utf-8"
)
print("Batch:", batch["batch_id"])
print("Status:", batch["status_url"])
```

The `202` means the service has accepted the work, not that any images have finished. The returned items include their assigned `item_id`, caller `custom_id`, and effective callback destination.

To send one result to a different endpoint, set `callback_url` on that item before submitting. Omitting it uses the batch default; setting it to null does not disable a batch-level callback.

The original API accepts configured aliases such as `flash` and `sunburst`. Choose one that is deployed and accessible in your environment. For text-to-image jobs, use `operation="generate"` and omit each item's `images`; model-specific sizing options differ by provider.

If the submission times out after the server has accepted it, do not blindly submit the same batch again. This endpoint does not implement a caller-supplied idempotency key.

## Polling is still useful

Callbacks let the application react without constantly checking status. Polling still helps with progress reporting and recovering from a callback endpoint that was unavailable.

Using the saved submission response, this example checks status and downloads any successful images to known item-ID filenames:

```python
import json
import os
from pathlib import Path

import httpx
from azure.identity import DefaultAzureCredential

submitted = json.loads(
    Path("submitted-image-batch.json").read_text(encoding="utf-8")
)
batch_id = submitted["batch_id"]
output = Path("edited-images")
output.mkdir(exist_ok=True)

with DefaultAzureCredential() as credential, httpx.Client(
    base_url=os.environ["IMAGE_BATCH_URL"].rstrip("/"),
    timeout=120,
) as client:
    token = credential.get_token(os.environ["IMAGE_BATCH_SCOPE"])
    response = client.get(f"/v1/batches/{batch_id}", headers={
        "Authorization": "Bearer " + token.token,
    })
    response.raise_for_status()
    status = response.json()
    print(status["status"], status["counts"])

    for item in status["items"]:
        print(
            item["custom_id"], item["status"],
            "callback:", item["callback_status"],
            item["error"], item["callback_error"],
        )
        if item["status"] == "succeeded":
            item_id = item["item_id"]
            if not isinstance(item_id, str) or not item_id.isascii() or not item_id.isdigit():
                raise RuntimeError("Unexpected item ID")
            image = client.get(
                f"/v1/batches/{batch_id}/items/{item_id}/result",
                headers={
                    "Authorization": "Bearer " + credential.get_token(
                        os.environ["IMAGE_BATCH_SCOPE"]
                    ).token,
                },
            )
            image.raise_for_status()
            (output / f"{item_id}.png").write_bytes(image.content)
```

Run this again later if the batch is still queued or in progress. Terminal batch states for this workflow are `completed`, `completed_with_errors`, and `failed`.

Notice that image status and callback status are separate. A successfully generated image may still have a callback that is retrying or has failed. Batch completion describes image processing, not successful delivery of every webhook.

## What happens when something fails?

Callback delivery has its own retry schedule. If your receiver returns a non-2xx response or cannot be reached, the worker retries delivery, up to eight attempts by default. It reuses the saved image rather than generating it again just because your webhook was down.

Return success only after you have durably accepted the result. Acknowledge before saving it and a receiver crash can lose work. Save it but lose the HTTP response and the worker can deliver it again. That is why the receiver needs to be idempotent.

The image queue is also **at least once**. Persisted terminal jobs are skipped on subsequent deliveries, but there is an important gap: if Foundry generates an image and the worker crashes before saving the result, a later delivery can generate it again.

That can mean duplicate images and duplicate charges. Recoverable queue processing is not exactly-once execution.

There are a few other boundaries worth keeping in mind. The default request limit is 100 items, with up to five PNG/JPEG input images per item and a 20 MiB decoded limit per image. Keep prompts below 30,000 characters; this workflow currently truncates the persisted prompt at that length. It returns one PNG per image job and exposes a narrow set of options rather than every model parameter.

The blob lifecycle deletes inputs and outputs after seven days; Table status records need a separate cleanup policy. Download or move images you need to keep. This `items` workflow does not expose a batch-cancellation operation, so plan admission and spending limits before submitting a large workload.

## Before using this beyond a demo

The supplied deployment is a useful starting point, not a complete multi-tenant service.

Entra authentication and the API's scope/app-role checks control who can call the service; they do not implement per-caller ownership of individual batches. Add those access boundaries, request-size controls, and spending limits before sharing the service across tenants or unrelated callers.

Callback destinations need particular attention. The current URL check requires HTTPS by default, but it does not prevent calls to private or link-local addresses. Use approved callback destinations and network controls rather than letting untrusted callers supply arbitrary URLs. The worker does not follow redirects, but that is not sufficient protection on its own.

Monitor queue age, throttling, failed image requests, and exhausted callback retries. Review network isolation and data retention, and test worker restarts and storage failures before depending on the service. Blob writes, Table updates, and queue submissions are not one atomic transaction; a production deployment needs reconciliation for partial submissions.

Finally, workers scaling to zero does not make the entire system free. The API, registry, storage, and logs still have costs, alongside model calls and any repeated generations.

## Final thoughts

The models can stay in Foundry. What changes is how the application manages the work around them.

With a small API, durable storage, and queue-driven workers, we can submit image jobs in batches, work within deployment quotas, and send each result back when it is ready.

The application no longer needs to keep a request open while an image is generated. It needs a durable place to accept the result, a way to correlate it with the original request, and sensible handling for the cases where delivery happens more than once.

You can find the implementation, deployment templates, and configuration details in the [project repository](https://github.com/akanieski/ai-batch-image-api/tree/c4263a7e729e4e48298beacbf841eea831d4906f).
