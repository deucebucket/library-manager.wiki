# FAQ

## General

### Is it free?

The app is open source. Hosted providers may require their own API credentials or quotas. Ollama and reachable OpenAI-compatible local servers can run without a hosted AI key.

### Does it work with Audiobookshelf?

Yes. Enable series grouping to produce the familiar `Author/Series/1 - Title` structure. Verify the naming template against your existing Audiobookshelf library before applying a large batch.

### Does it move files or only rename folders?

It can move an entire book folder or a loose media file into a generated destination. The database path is updated to the containing book folder. Current releases do not merge a non-empty destination folder; that is treated as a possible different version/narrator and is blocked. [PR #302](https://github.com/deucebucket/library-manager/pull/302) merged a separate, opt-in pre-sort into `develop` that combines recognized multipart sibling folders into a new empty destination. That operation does not concatenate tracks or create an M4B.

### Can I undo a fix?

Yes. History records the original and new paths, and the History page provides Undo when both sides pass path-safety checks. Ambiguous states are blocked for manual investigation.

### Can it guarantee that nothing is ever lost?

No software can guarantee against hardware failure or outside changes. The beta.161 #300 apply-fix design improves this boundary: it records a pre-move inventory with SHA-256 file hashes, verifies the complete destination inventory, records a verified rollback or a manual-recovery state, and exposes the receipt from History. A receipt is evidence of the handoff, not a replacement for filesystem and hardware backups.

[PR #302](https://github.com/deucebucket/library-manager/pull/302) applies the same principle to watch pre-sort handoffs (since beta.162): exact per-file source/destination mappings, size/hash verification, durable progress, verified rollback, startup recovery, and full-manifest Undo preflight. It is merged but not yet in a published release.

### Will pre-sort turn chapters into separate books?

The beta.162 `develop` flow does not auto-split ordinary chapter-like files. Explicit Book/Volume markers can create a high-confidence assignment, and files sharing the same marker or fingerprint identity remain together. Generic distinct titles require review; shared or unassigned files block apply. Flattening is limited to one redundant nested wrapper; multiple top-level nested audio folders are blocked because they may be separate books.

## Metadata and AI

### Which metadata sources are used?

Skaldleita/BookDB, Audnexus, OpenLibrary, Google Books, and Hardcover can contribute metadata. Candidate validation filters garbage, mismatched authors, placeholders, and third-party summary/derivative matches.

### Do I need to register for a Skaldleita key?

No on Library Manager `0.9.0-beta.168` or newer. When no personal key is saved,
Library Manager uses a bundled credential limited to 300 requests/hour per
source IP. A personal key remains optional and permits 300 requests/hour per
key, but provides a dedicated credential and email-based recovery. Audio
identification also allows 10 uploads/minute per source IP and 100 GPU jobs/hour
per authenticated caller.

Skaldleita still applies source blocks, minimum-version policy, and signed-client
verification before authorizing either key. A rejected personal credential is
never retried with the shared credential.

### Which AI providers are supported?

Gemini, OpenRouter, Ollama, and llama.cpp/OpenAI-compatible servers. Provider chains and model IDs are configured in Settings. Local endpoints must be reachable from the app process; in Docker, `localhost` points to the container.

### Can I use it without an AI key?

You can use local AI endpoints without a hosted key, subject to their own setup. The default hosted Skaldleita integration needs no signup on beta.168 or newer; other metadata services may have separate credential requirements.

## Library behavior

### Can it handle multiple libraries?

Yes. Add multiple configured paths, or mount multiple container paths in Docker. Every path the app can modify must be inside a configured root.

### Does it preserve narrator versions?

Narrator/version hints are included in matching and naming. A non-empty destination is never merged automatically.

### What about ebooks?

Ebook management is optional. Enable it in Settings; supported ebook formats can be validated and ISBN metadata can be used for lookup.

### Can I exclude folders?

Known system/temporary/cache folders and collection structures are skipped by the scanner. Keep other content outside configured library roots when it must never be touched.

### Can I embed metadata in audio files?

Yes, as an opt-in setting. Supported formats and backup-sidecar behavior are documented in [[Configuration]].

## Docker

### Why can't the app see my files?

The host path must be mounted into the container, and Settings must use the container-side path. See [[Docker Setup]].

### What port does it use?

Container port `5757`. You can publish a different host port, such as `5758:5757`.
