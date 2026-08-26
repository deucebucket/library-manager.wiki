# Video Organization API (Advanced Development Beta)

`video_organization_service.py` is a separate mutation adapter for narrowly scoped movie root moves. It does not run inside the general Flask application or the read-only music service.

The service always binds to `127.0.0.1` and uses port `5759` by default. Its only routes are:

- `GET /health`
- `POST /api/v1/video/move`
- `POST /api/v1/video/move/verify`

`PUT`, `PATCH`, and `DELETE` are rejected. Request bodies are capped at 64 KiB, and request logging is suppressed.

## Configuration

Configure credentials and path mappings through environment/secrets, never through a request body:

| Variable | Purpose |
| --- | --- |
| `LM_VIDEO_DB` | Absolute path for the mode-0600 receipt database. |
| `LM_VIDEO_CAPABILITY_SECRET` | Shared HMAC secret of at least 32 bytes. |
| `LM_VIDEO_ROOTS_JSON` | Opaque root IDs mapped to configured Radarr root paths. |
| `LM_VIDEO_LIBRARIES_JSON` | Opaque library IDs mapped to Jellyfin library item IDs. |
| `LM_RADARR_URL` / `LM_RADARR_API_KEY` | Radarr connection. |
| `LM_JELLYFIN_URL` / `LM_JELLYFIN_API_KEY` | Jellyfin visibility and idle-observation connection. |
| `PORT` | Optional loopback port; default `5759`. |

The service requires at least two distinct absolute roots, one library, and a 32-byte capability secret. Configure narrow media roots. Broad, overlapping, or filesystem-root mappings exceed the intended authority boundary.

## Approval and verification contract

Move requests use canonical compact JSON with sorted keys and an `X-LM-Video-Capability: sha256=<hex>` HMAC-SHA256 signature. Bodies use opaque configured root/library IDs and stable Radarr/provider identities; titles, configured paths, credentials, and exception prose are excluded from receipts.

A valid signature does not bypass policy. The service requires an approved movie-length Movie plan, exact configured scope, authoritative idle evidence, and one-use receipt constraints. It asks Radarr to move files, then commits only after exact Radarr destination readback and exact TMDb/IMDb identity in the configured Jellyfin library.

If a postcondition fails, the service requests and verifies a rollback. An unverified rollback returns `manual_recovery` and is never reported as committed. Failed-before-move and verified-rollback receipts may be deliberately retried; active and committed approvals may not be reused.

The separately signed `/api/v1/video/move/verify` request is non-mutating. It binds the exact approved plan to an existing committed operation and freshly checks Radarr and Jellyfin. It cannot create a receipt, call a move/rollback verb, or verify a different plan under the same operation.

This is an advanced development interface, not part of the normal application startup. Keep it loopback-only and place any remote orchestration behind an independently reviewed local boundary.
