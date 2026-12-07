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

The example follows the implementation on the repository's [`akanieski-azure-deployment` branch](https://github.com/akanieski/ai-batch-image-api/tree/akanieski-azure-deployment).

The API routes jobs through configured model aliases. The reference configuration includes `flash` for the MAI image provider and `sunburst` for the GPT image provider. The caller chooses an alias; the worker handles the endpoint and request format for that deployment.

If you already have Foundry models, the [configuration and Bicep templates](https://github.com/akanieski/ai-batch-image-api/tree/akanieski-azure-deployment/infra) show how the aliases map to providers and deployment names. The supplied deployment script provisions a complete reference environment, including model deployments. Adapt that wiring if you want to reuse existing resources rather than create another set.

For the reference deployment you will need Azure CLI 2.60 or later, PowerShell 7 or later, resource deployment and role-assignment permissions, and model access and quota in your chosen region.

From a checkout of the branch, run the following in PowerShell, replacing the subscription placeholder:

```powershell
az login

$env:IMAGE_BATCH_API_KEY = [guid]::NewGuid().ToString()
$env:IMAGE_CALLBACK_SECRET = [guid]::NewGuid().ToString()

.\infra\deploy.ps1 `
    -Subscription "<subscription-id>" `
    -ResourceGroup "rg-imgbatch-demo" `
    -Location "swedencentral" `
    -ApiKey $env:IMAGE_BATCH_API_KEY `
    -CallbackSigningSecret $env:IMAGE_CALLBACK_SECRET
```

The script creates the supporting infrastructure, builds the API and worker images in Azure Container Registry, then deploys the applications. It prints the API URL when it finishes.

The reference configuration uses `swedencentral`. Check [current model and region availability](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability) rather than assuming every subscription has access to the same deployments.

The API and worker use managed identities for Storage access, and the worker uses its managed identity to call Foundry. The templates disable Storage shared-key authentication and Foundry local-key authentication. The shared API key above protects callers' access to this batch service; it is not a Foundry key.

**Do not omit `-ApiKey` on an exposed deployment.** An empty key disables the application's key check. Keep the callback-signing secret separate from the caller API key, and provide that same signing secret to your callback receiver through its secret configuration.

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

Below is a small FastAPI receiver. It verifies the signature and timestamp, then stores the callback in a SQLite inbox before acknowledging it. The `(batch_id, item_id)` primary key makes repeated deliveries a no-op for this storage step.

Save this as `receiver.py`:

```python
import hashlib
import hmac
import os
import sqlite3
import time
from contextlib import closing

from fastapi import FastAPI, Header, HTTPException, Request, Response

app = FastAPI()
secret = os.environ["IMAGE_CALLBACK_SECRET"].encode("utf-8")
if not secret:
    raise RuntimeError("IMAGE_CALLBACK_SECRET must not be empty")
database = os.environ.get("CALLBACK_DB", "image-callbacks.sqlite3")

with closing(sqlite3.connect(database)) as db:
    db.execute("""
        CREATE TABLE IF NOT EXISTS callbacks (
            batch_id TEXT NOT NULL,
            item_id TEXT NOT NULL,
            custom_id TEXT,
            status TEXT NOT NULL,
            payload BLOB NOT NULL,
            PRIMARY KEY (batch_id, item_id)
        )
    """)
    db.commit()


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
):
    raw = await request.body()
    verify_signature(x_signature, raw)
    if x_image_status not in {"succeeded", "failed"}:
        raise HTTPException(400, "Invalid image status")

    with closing(sqlite3.connect(database)) as db:
        db.execute(
            """INSERT INTO callbacks
               (batch_id, item_id, custom_id, status, payload)
               VALUES (?, ?, ?, ?, ?)
               ON CONFLICT(batch_id, item_id) DO NOTHING""",
            (x_batch_id, x_item_id, x_custom_id, x_image_status, raw),
        )
        db.commit()
    return Response(status_code=204)
```

Install the receiver dependencies and start it with:

```powershell
python -m pip install fastapi uvicorn httpx
python -m uvicorn receiver:app --host 127.0.0.1 --port 8000
```

The local address is useful for development, but the deployed worker cannot call your workstation's localhost. Host the receiver behind a reachable HTTPS endpoint, and persist the inbox on durable storage. A local SQLite file is a simple single-instance demonstration, not a shared database for several receiver replicas.

The five-minute timestamp window is a receiver policy to limit replay; keep its clock synchronized. Each delivery attempt gets a fresh signature. The inbox key handles duplicate deliveries within that window.

**One important limitation:** the current signature covers the timestamp and body, not the correlation headers. Do not treat those headers as independently authenticated routing instructions. Keep the receiver private to trusted senders where possible, validate correlation against expected work, and extend the signed contract if your trust model requires cryptographically bound identifiers.

After acceptance, a separate application task can read the stored JSON, decode `data[0].b64_json` for successful images, or handle `error` for failures. Keeping that work outside the HTTP handler lets the endpoint acknowledge promptly. For downstream business actions, use an inbox/outbox or another idempotent processing strategy; deduplicating receipt alone does not make every later action exactly once.

## Submitting a batch

Now let's submit two product photos for the same background edit. Save them locally as `product-front.png` and `product-side.png`.

Set the API and callback addresses in your terminal:

```powershell
$env:IMAGE_BATCH_URL = "https://<your-api-app>.azurecontainerapps.io"
$env:IMAGE_CALLBACK_URL = "https://<your-callback-host>/callbacks/images"
```

The following Python script sends the images as base64 strings. Use the same `IMAGE_BATCH_API_KEY` value that was supplied during deployment.

```python
import base64
import json
import os
from pathlib import Path

import httpx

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

with httpx.Client(
    base_url=api,
    headers={"Authorization": "Bearer " + os.environ["IMAGE_BATCH_API_KEY"]},
    timeout=120,
) as client:
    response = client.post("/v1/batches", json={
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

submitted = json.loads(
    Path("submitted-image-batch.json").read_text(encoding="utf-8")
)
batch_id = submitted["batch_id"]
output = Path("edited-images")
output.mkdir(exist_ok=True)

with httpx.Client(
    base_url=os.environ["IMAGE_BATCH_URL"].rstrip("/"),
    headers={"Authorization": "Bearer " + os.environ["IMAGE_BATCH_API_KEY"]},
    timeout=120,
) as client:
    response = client.get(f"/v1/batches/{batch_id}")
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
                f"/v1/batches/{batch_id}/items/{item_id}/result"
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

Add identity-based caller authorization, per-caller access boundaries, request-size controls, and spending limits. A shared key alone does not isolate one caller's images from another's.

Callback destinations need particular attention. The current URL check requires HTTPS by default, but it does not prevent calls to private or link-local addresses. Use approved callback destinations and network controls rather than letting untrusted callers supply arbitrary URLs. The worker does not follow redirects, but that is not sufficient protection on its own.

Monitor queue age, throttling, failed image requests, and exhausted callback retries. Review network isolation and data retention, and test worker restarts and storage failures before depending on the service. Blob writes, Table updates, and queue submissions are not one atomic transaction; a production deployment needs reconciliation for partial submissions.

Finally, workers scaling to zero does not make the entire system free. The API, registry, storage, and logs still have costs, alongside model calls and any repeated generations.

## Final thoughts

The models can stay in Foundry. What changes is how the application manages the work around them.

With a small API, durable storage, and queue-driven workers, we can submit image jobs in batches, work within deployment quotas, and send each result back when it is ready.

The application no longer needs to keep a request open while an image is generated. It needs a durable place to accept the result, a way to correlate it with the original request, and sensible handling for the cases where delivery happens more than once.

You can find the implementation, deployment templates, and configuration details in the [project repository](https://github.com/akanieski/ai-batch-image-api/tree/akanieski-azure-deployment).
