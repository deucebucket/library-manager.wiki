# How It Works

## User workflow

```text
Watch pre-sort → scan → identify candidates → review queue → apply selected fixes → verify in history
```

The scanner examines configured roots, ignores known system/collection structures, validates eligible audio/ebook files, and creates or updates book records. Processing can be started from the dashboard or run on the configured interval.

## Verified watch pre-sort (beta.162 on `develop`)

[PR #302](https://github.com/deucebucket/library-manager/pull/302) merged an opt-in pre-sort stage for direct children of the configured watch folder into `develop`. It is not yet in a published release. The implementation:

- splits explicit multi-book bundles, assigning multiple chapter files with the same book marker or fingerprint identity to one destination folder;
- combines recognized `CD`/`Disc`/`Part` sibling folders into one unsuffixed folder with part-prefixed, collision-safe filenames;
- flattens one redundant nested wrapper without overwriting names;
- blocks flattening when audio spans multiple top-level nested folders because they may be separate books; and
- leaves ambiguous or partially assigned bundles pending instead of guessing.

Every file and directory in a source tree must remain unchanged for the configured settle time. Apply re-hashes every regular source file, stores the exact source/destination mapping and SHA-256 receipt before the first move, verifies every destination, and records per-file progress. Failure triggers a verified compensating rollback; startup reconciles interrupted Apply or Undo operations. Duplicate operations are atomically blocked, and the normal watcher reserves both sides of an in-flight handoff.

A successful Undo verifies every restored source and returns the plan to Pending review. Shared companions, symlinks, unsupported entries, source changes, exact/case-variant collisions, changed roots, and ambiguous recovery states block file movement. Multipart merge changes folder layout only; it does not concatenate tracks or convert audio to M4B.

![Pre-sort plan inventory](images/presort-review.png)
![Committed pre-sort receipt](images/presort-committed-receipt.png)
![Verified pre-sort rollback](images/presort-rollback-receipt.png)

## Identification pipeline

The default modular order is:

1. Audio identification (when enabled; Skaldleita/BookDB or a configured fallback)
2. Audio credits and narrator information
3. Skaldleita requeue/verification when applicable
4. API metadata lookup
5. AI verification

Folder and filename hints remain a fallback for items that earlier layers cannot identify. The configured provider chains determine which available service is tried first and which are fallbacks.

Beta.168 selects one Skaldleita credential before sending: the saved personal
key, or the bundled shared key when no personal key exists. Every protected
route is signed with the real Library Manager version. Source blocks,
minimum-version policy, and signature validation run before key authorization;
`401`/`403` abort the task and suppress further protected metadata/audio
workflow traffic until restart or explicit personal-key replacement/removal.
Settings key validation reports rejection without arming that workflow state.
`429` remains recoverable after its retry delay.

## Candidate checks

Results are compared with the current title, author hints, language preference, and series information. Garbage title/author matches, placeholder authors, and third-party summary/derivative matches are rejected unless the source itself clearly indicates that the item is a summary. Uncertain or drastic changes are held for review according to the safety settings.

## Naming and moves

After a suggestion is approved, the app builds a sanitized destination inside a configured library/watch root. It can move a complete folder or a loose media file into a generated book folder. The database path, history, and queue are updated as part of the apply operation; metadata embedding and post-processing hooks run as separate optional work after a successful apply.

## Apply-fix handoff receipts (beta.161 on `develop`)

Merged [PR #301](https://github.com/deucebucket/library-manager/pull/301) added the #300 safety design to `develop`; it remains unreleased:

1. Preflight rejects unsafe roots, existing file collisions, and known database path collisions.
2. Before changing the filesystem, the app stores a durable operation row and a complete source inventory.
3. The inventory includes every relative directory/file path, entry type, size, and SHA-256 hash for files (symlink targets are recorded without following them).
4. After the move, the destination inventory must exactly match the source inventory before the database transaction commits.
5. If the database commit or verification fails, the filesystem move is compensated without overwriting either side; the original inventory is checked again.
6. Startup recovery looks for interrupted `applying` operations and either rolls them back and verifies them or marks them for manual recovery.

The beta.161 implementation stores this receipt data in SQLite and exposes it from History through a receipt badge and inventory modal. A verified receipt substantially improves auditability; it cannot protect against a failing disk, permissions changed outside the app, or an operator manually altering files during a move.

![History transfer receipts](images/transfer-receipts-history.png)
![Committed transfer receipt](images/transfer-receipt-committed.png)
![Rollback transfer receipt](images/transfer-receipt-rollback.png)

## Undo and history

History retains original and new paths, status, errors, and optional metadata-embedding results. Undo validates both paths against configured roots before moving the item back. If the source/destination state is ambiguous, the operation is blocked rather than overwritten.
