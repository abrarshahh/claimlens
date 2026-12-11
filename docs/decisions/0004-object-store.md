# 0004: Use SeaweedFS as the Local S3-Compatible Object Store

## What

Run SeaweedFS (`chrislusf/seaweedfs:4.57`) in `compose.yaml` with its S3 gateway enabled (`server -s3 -dir=/data -ip.bind=0.0.0.0 -s3.config=/etc/seaweedfs/s3.json`), backed by a named Docker volume (`seaweedfs_data`), bound to `127.0.0.1:${S3_HOST_PORT:-8333}:8333`, and accessed from `claimlens_providers` via `boto3`.

## Why

- Provides an S3-compatible API locally so `claims_api` (presigned/direct uploads) and `ingestion` (fetching claim documents, images, and audio) use the exact same `boto3` client code locally and in AWS.
- Single lightweight container with a built-in `/healthz` endpoint and static identity authentication via `-s3.config`.
- Permissive Apache-2.0 license with pinned image tags (`4.57`) for reproducible local environments.

## Alternatives

- **MinIO**: Widely used S3-compatible server, but AGPL-3.0 licensing and heavier resource footprint make SeaweedFS a cleaner fit for local dev.
- **LocalStack**: Simulates many AWS services (S3, SQS, Step Functions), but heavier to boot and less focused than a dedicated object store when Redis Streams already handles local events.
- **Local filesystem directory**: Zero setup, but diverges from S3 APIs (presigned URLs, bucket/key semantics, ETags) and forces conditional code paths in `claimlens_providers`.

## What Breaks If Swapped

- Only `compose.yaml`, `infra/docker/seaweedfs/s3.json`, and the `S3_*` environment variables (`S3_ENDPOINT_URL`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET`, `S3_REGION`) change.
- `claimlens_providers.storage.s3_compatible` uses standard `boto3` S3 calls, so swapping SeaweedFS for MinIO or AWS S3 requires zero code changes in `services/`.

## Cost

- **Local**: \$0.00 (Docker container).
- **Cloud**: Pay-per-GB storage and request pricing on AWS S3.

## AWS Equivalent

- **Amazon S3** (with IAM roles/policies for service access instead of static `s3.json` credentials, and omitting `endpoint_url` so `boto3` targets AWS S3 directly).
