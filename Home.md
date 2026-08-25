# Library Manager Wiki

**Smart audiobook library organizer with multi-source metadata and AI verification.**

Library Manager is a local web app for scanning audiobook (and optionally ebook) libraries, identifying incomplete or misleading metadata, and proposing safe path changes.

## Start here

- [[Complete Beginner's Guide|Complete-Beginners-Guide]] — beginner-friendly Docker or Python setup
- [[Installation]] — concise installation and first-run checklist
- [[Installing the Development Version on Windows|Installing-Development-Version-on-Windows]] — Windows test/contributor setup for `develop`
- [[Docker Setup]] — Docker, Unraid, Synology, Dockge, and Portainer
- [[Configuration]] — settings, naming templates, providers, and backups
- [[How It Works]] — scan, identify, review, and apply flow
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

[PR #302](https://github.com/deucebucket/library-manager/pull/302) merged an opt-in verified pre-sort into `develop`: multi-book splits, multipart sibling-folder merges, safe single-wrapper flattening, complete SHA-256 handoff inventories, verified rollback/startup recovery, and a dedicated review UI. This is beta.162 development behavior and is not yet in a published release.

[PR #304](https://github.com/deucebucket/library-manager/pull/304) merged beta.163 ffmpeg and service-level memory containment into `develop`. Production audio probes now select audio-only streams and run behind bounded allocation, thread, process-address-space, cgroup-memory, and swap limits.

![Verified pre-sort review](images/presort-review.png)

## Safe changes

The app validates paths against configured roots, rejects unsafe or conflicting destinations, records history, and supports undo. The beta.161 work merged into `develop` through [PR #301](https://github.com/deucebucket/library-manager/pull/301) adds the #300 apply-fix handoff design: a pre-move inventory with SHA-256 file hashes, destination verification, durable operation records, startup rollback/recovery for interrupted operations, and a History-page receipt viewer. It remains unreleased and is not an absolute guarantee against hardware or filesystem failure.

![History transfer receipts](images/transfer-receipts-history.png)

## Getting help

- [GitHub Issues](https://github.com/deucebucket/library-manager/issues) — reproducible bugs
- [GitHub Discussions](https://github.com/deucebucket/library-manager/discussions) — questions and ideas

_Wiki verification baseline: 2026-08-25. Check the release notes and repository before relying on beta-only behavior._
