---
name: arvancloud-storage
description: (Unofficial) ArvanCloud Object Storage (S3-compatible) via MCP (storage_*) - buckets, ACL and policies, CORS, lifecycle, versioning, object lock, replication, custom domains, static websites, acceleration (CDN), antivirus, usage stats.
---
Follow the `arvancloud` skill's account rules (production, approval per write, verify after).

- Start with `storage_bucket_list` / `storage_bucket_get`; stats via `storage_stats_*` and `storage_metrics_get`.
- **Exposure**: `acl_update public`, `bucket_policy_*` with a `*` principal, `website_update`, `bucket_download_create isPublic` make data public. Show what becomes readable and confirm. Default to private + signed URLs.
- **Policies**: `bucket_policy_create` fails with 409 if one exists: `get` then `update`. Show the full old and new statement.
- **CORS / lifecycle / tags**: `cors_update` and `tag_update` replace the whole set; fetch, merge, show diff. Lifecycle expiration deletes objects: state prefix, age and estimated object count; prefer creating with `lifecycle_status_update active=false` first.
- **Protection**: enable `versioning_update` before risky changes. Object lock (`lock_update`, `lockEnabled` at create) cannot be undone and blocks deletes for the retention period: confirm the duration explicitly.
- **Replication**: `syncOnDelete: true` propagates deletes; `replication_sync` can overwrite destination objects.
- **Credentials**: `storage_credentials_get` returns the access key only (secret is redacted, panel only). `storage_credentials_refresh` **invalidates the current S3 keys** for every client: never without explicit approval. Keep S3 keys in a secret store (keyring, `pass`, Vault, CI secrets), never in repository files.
- For object-level work (copy/sync/list objects) use an S3 client (`rclone`, `aws s3 --endpoint-url https://s3.<region>.arvanstorage.ir`) with credentials from a secret store; verify the endpoint for the bucket's region from `bucket_get`.
- Irreversible: `bucket_delete`, `incomplete_upload_purge`, `acceleration_cache_purge` (origin load spike), `multi_zone_enable`. Separate approval each.
