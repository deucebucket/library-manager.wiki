# Troubleshooting

## The app cannot find a library path

Check that the path exists from the same environment as Library Manager. In Docker, inspect the volume mount and use its container-side path (for example `/audiobooks`) in Settings. A host path entered inside the container will fail.

## Permission denied

The process must read the library and write the destination, history database, and data directory. For Docker, check host ownership and, on NAS deployments, set matching `PUID`/`PGID`. Avoid broad recursive permission changes; change ownership/permissions only on the intended application and library directories.

## A proposed author/title is wrong

Leave it pending or reject it from the queue. Do not apply uncertain changes. Adjust language/provider/safety settings, edit the book manually, or rescan after correcting the source folder.

## An apply operation is blocked

Common reasons include an existing non-empty destination, a destination assigned to another book, a path outside configured roots, or a missing source. Inspect the error in History and correct the path or destination before retrying. The app deliberately does not merge non-empty folders or overwrite ambiguous data.

## An interrupted apply or rollback is reported

On `develop` builds at beta.161 or newer, restart recovery checks interrupted `applying` operations and their source/destination/rollback inventories. If the complete inventory can be restored, the item returns to pending; otherwise it is marked for manual recovery. The History page exposes receipts for operations that created them. Do not delete either side until the paths and inventory records have been inspected; use the SQLite backup and logs when a detailed audit is needed. This behavior entered `develop` through [PR #301](https://github.com/deucebucket/library-manager/pull/301).

## Want to undo a fix

Open **History**, select **Undo**, and check the result. Undo is blocked if both source and destination exist or either path leaves a configured root. Resolve that ambiguity manually rather than overwriting a side.

## A series is not detected

Enable series grouping, confirm the title/series metadata, and run a deep rescan. A custom template must include the series fields you want to use.

## Provider errors or rate limits

Check the selected provider, model ID, endpoint reachability, and credentials in Settings. The request limiter defaults to 200 requests/hour and can be adjusted between 10 and 500. Wait for provider backoff/circuit-breaker recovery before repeatedly retrying a batch.

## Skaldleita denied this client

Use Library Manager `0.9.0-beta.168` or newer. Older Docker/Unraid builds can
report an invalid client version and are intentionally denied before matching
work begins. A `401` means the selected credential was rejected; a `403` means
the client, version, signature, or source address was denied. Both are terminal
for protected metadata/audio workflows so a broken instance cannot keep looping
or downgrade from a rejected personal key to the shared key. Settings validation
reports a rejected saved key without arming that terminal workflow state.

Update Library Manager and restart the app, or explicitly replace/remove the
saved personal key in Settings to clear the workflow denial state. A `429` is
temporary; wait for its displayed `Retry-After` interval rather than repeatedly
clicking Search or restarting.

## Database locked or worker appears stuck

Stop overlapping scans/process requests and allow the current worker to finish. Restart the app if the lock persists, then inspect logs for the first error. Keep only one active worker per data directory.

## Watch-folder items are not moving

Check that watch mode, source/output paths, and permissions are configured. Files younger than the configured minimum age are intentionally deferred. Hard links require the watch and output filesystems to match; when they do not, the app fails without deleting the source.

## A pre-sort plan is pending or blocked (beta.162 on `develop`)

This applies when testing `develop` after [PR #302](https://github.com/deucebucket/library-manager/pull/302). Open **Pre-sort** and expand the inventory. Medium-confidence split plans require manual Apply. A flatten plan spanning multiple top-level nested audio folders is non-applicable because those folders may be separate books. An unassigned companion, symlink, unsupported nested entry, exact/case-variant collision, changed source, or active overlapping handoff also blocks movement. Multipart sibling folders wait as a group until every part satisfies the settle time.

## Pre-sort Undo is unavailable or reports manual recovery

Do not delete either side. Undo requires every recorded destination to retain its expected size and SHA-256 hash and every original source to be absent. It refuses to make a partial move if both sides exist, neither side exists, or any content changed. A successful Undo returns the plan to Pending review; use **Treat as One Book** only when intentionally releasing the restored bundle to normal ingestion.

## Logs and bug reports

Direct installs log to the application log. Docker users can run:

```bash
docker compose logs -f library-manager
```

Settings can generate a bug report containing version, sanitized configuration, recent errors, and system information. Do not post API keys, secrets, database files, or complete library paths publicly.

For unresolved problems, open a [GitHub Issue](https://github.com/deucebucket/library-manager/issues) with the app version, reproduction steps, relevant sanitized logs, and whether the install is Docker or Python.
