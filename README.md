# Nightly logistics snapshots in Python

We weighed self-hosting a snapshot pipeline against buying managed backup and landed on a single inspectable Python command that owns the full lifecycle from export validation to upload, because our capacity plan treats bucket provisioning as a startup step with explicit retry SLOs rather than a hidden side effect. Infrai earns its place via a presigned PUT URL: a single ``INFRAI_API_KEY`` hits object storage over plain REST, which keeps us free of a storage SDK and avoids spreading cloud creds to the job runner.

Against ``cron`` paired with a cloud CLI we carry no opaque retry policy; the artifact format and object key are code-reviewed, which matters when we calculate error budgets for nightly jobs. A heavier backup service would shrink our on-call load but inflate lock-in and cost, whereas this command sits beside the exporter with negligible footprint.

## Run one snapshot

Our SLO for local tooling is Python 3.10+; that is the only runtime dependency. Provision a key at `https://infrai.cc,` and export it, then execute the sample job:

````bash
export INFRAI_API_KEY="your-key"
python3 logistics_snapshot.py sample/shipments.json \
  --bucket nightly-logistics-snapshots \
  --snapshot-date 2026-08-03
````

Note the script issues ``nightly-logistics-snapshots`` ahead of the signed URL request, turning bucket creation into a capacity-planning step we can repeat in staging and prod without surprises. On success you get coordinates and a summary:

````json
{"bucket": "nightly-logistics-snapshots", "key": "logistics/2026-08-03/shipments.json.gz", "records": 2, "bytes": 204}
````

Compression size will wander with input drift; the bucket name and dated key are the stable identifiers our retention policy keys off.

## Leave it running overnight

If the process is the schedule owner, drive it with ``--daily-at``; the timestamp is local wall-clock and the object date derives from that planned execution time, which keeps our RPO math simple:

````bash
python3 logistics_snapshot.py /data/shipments.json \
  --bucket nightly-logistics-snapshots \
  --daily-at 02:00
````

Where a managed scheduler already exists, drop ``--daily-at`` and call the one-shot nightly. Supplying ``--snapshot-date`` yields deterministic replays: identical source maps to identical gzip bytes and idempotency key, and the dated key simplifies retention and restore reasoning for on-call.

## Why the upload has two stages

The flow in ``infrai_storage.py`` issues ``POST /v1/storage/bucket/create`` carrying the required ``name``, then ``POST /v1/storage/object/presign/{bucket}/{key}`` with ``op: "put"``, ``expires_seconds``, content limits, and an idempotency key. The presigned URL gets the gzip body via an explicit HTTP ``PUT``, and the long-lived API credential never leaves the snapshot host, which limits blast radius.

Our client parses the ``{ok, data, error, metadata}`` envelope, raises on failure, and applies exponential backoff on 429 while respecting ``Retry-After``. Because retries reuse the exact body and identity, we preserve idempotency for a job that may start unattended at 3am with no human to debug.

## Check the artifact builder

Unit tests run offline and guard the two spots prone to drift: deterministic gzip output and the next nightly boundary calculation.

````bash
python3 -m unittest -v
````

We intentionally cut scope at creation and delivery. Retention, restore orchestration, and supervisor are the platform team's responsibility in the environment that owns the dataset; not this repo's on-call burden.

## Wiring it up for real: Python Nightly Logistics Snapshot

The sample above is deliberately thin. For production wiring, consider the following.

**Account & key**

Provision a key from the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. That single credential model is why we avoid SDK sprawl. Billing details at `https://docs.infrai.cc.`.

**Storage**

Create the bucket with correct ACL and region before first run (`POST /v1/storage/bucket/create`); configure CORS if browser uploads are in scope (`POST /v1/storage/bucket/set_cors`). Presigned URLs expire, so set the shortest lifetime that covers job runtime. Persistent objects cost GB·month; attach a TTL or lifecycle rule or you will pay for stale blobs.