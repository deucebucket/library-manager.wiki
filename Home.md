# Library Manager Wiki

**Smart audiobook library organizer with multi-source metadata and AI verification.**

Library Manager is a local web app for scanning audiobook (and optionally ebook) libraries, identifying incomplete or misleading metadata, and proposing safe path changes. The `develop` branch also contains opt-in, read-only video reconciliation and narrowly scoped media-service foundations.

## Start here

- [[Complete Beginner's Guide|Complete-Beginners-Guide]] — beginner-friendly Docker or Python setup
- [[Installation]] — concise installation and first-run checklist
- [[Installing the Development Version on Windows|Installing-Development-Version-on-Windows]] — Windows test/contributor setup for `develop`
- [[Docker Setup]] — Docker, Unraid, Synology, Dockge, and Portainer
- [[Configuration]] — settings, naming templates, providers, and backups
- [[How It Works]] — scan, identify, review, and apply flow
- [[Video Libraries|Video-Libraries]] — beta Movie/TV reconciliation and its safety boundary
- [[Video Organization API|Video-Organization-API]] — advanced loopback-only signed move service
- [[Music Inspection API|Music-Inspection-API]] — advanced read-only music evidence service
- [[Troubleshooting]] — path, permissions, provider, and recovery problems
- [[FAQ]] — common questions
- [[Release and PR Workflow]] — the documentation and verification checklist for changes

## What it does

- Scans configured library paths and identifies messy folder/file names.
- Uses Skaldleita/BookDB, Audnexus, OpenLibrary, Google Books, and Hardcover for metadata lookups.
- Uses a configurable AI chain: Gemini, OpenRouter, Ollama, or a llama.cpp/OpenAI-compatible server.
- Supports series grouping, custom naming templates, narrator/version preservation, multilingual naming, optional ebook management, and optional audio metadata embedding.
- Lets users review queue suggestions, apply an individual fix or batch, inspect history, and undo completed moves.
- Includes watch-folder processing, post-processing hooks, custom HTTP layers, and drop-in Python plugins.
- On `develop`, can independently enable Movie and TV dashboards that compare a configured Plex catalogue with disk without giving the browser file-move authority.

[PR #302](https://github.com/deucebucket/library-manager/pull/302) merged an opt-in verified pre-sort into `develop`: multi-book splits, multipart sibling-folder merges, safe single-wrapper flattening, complete SHA-256 handoff inventories, verified rollback/startup recovery, and a dedicated review UI. This is beta.162 development behavior and is not yet in a published release.

[PR #304](https://github.com/deucebucket/library-manager/pull/304) merged beta.163 ffmpeg and service-level memory containment into `develop`. Production audio probes now select audio-only streams and run behind bounded allocation, thread, process-address-space, cgroup-memory, and swap limits.

Beta.164–167 added the current video foundation to `develop`: TMDb/ffprobe identification components, file-level Plex reconciliation, independently enabled Movie/TV views, a capability-bound Radarr/Jellyfin move service, and a separately signed post-move verification contract. The dashboard remains read-only. Music inspection is also read-only and runs as a separate loopback service. These development features are not in the current `main` release.

[PR #309](https://github.com/deucebucket/library-manager/pull/309) merged beta.168 into `develop`. Skaldleita now works without signup through a bundled credential limited to 300 requests/hour per source IP. Personal keys remain optional. Signed version/client policy and source blocks run before either credential is authorized; `401`/`403` denials abort the task and suppress further protected metadata/audio workflow traffic until restart or explicit personal-key replacement/removal instead of downgrading or looping. Settings key validation still reports rejection without arming that workflow state. The paired [Skaldleita PR #184](https://github.com/deucebucket/skaldleita/pull/184) is deployed with beta.168 as its minimum Library Manager version.

![Optional personal key and no-signup shared access](images/skaldleita-shared-access-settings.png)

![Verified pre-sort review](images/presort-review.png)

## Safe changes

The app validates paths against configured roots, rejects unsafe or conflicting destinations, records history, and supports undo. The beta.161 work merged into `develop` through [PR #301](https://github.com/deucebucket/library-manager/pull/301) adds the #300 apply-fix handoff design: a pre-move inventory with SHA-256 file hashes, destination verification, durable operation records, startup rollback/recovery for interrupted operations, and a History-page receipt viewer. It remains unreleased and is not an absolute guarantee against hardware or filesystem failure.

![History transfer receipts](images/transfer-receipts-history.png)

## Getting help

- [GitHub Issues](https://github.com/deucebucket/library-manager/issues) — reproducible bugs
- [GitHub Discussions](https://github.com/deucebucket/library-manager/discussions) — questions and ideas

_Wiki verification baseline: 2026-08-26 against `develop` beta.168 (`871f7a8`) and `main` beta.157. Check the release notes and repository before relying on beta-only behavior._
