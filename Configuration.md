# Configuration

Configure Library Manager in **Settings**. The current UI groups options into **Library**, **Engine**, **Pipeline**, and **Integrations** tabs. Configuration is persisted as `config.json`, secrets as `secrets.json`, and library state as `library.db` in the selected data directory. Do not commit or share the secrets file.

## Library and processing

| Setting | Purpose |
| --- | --- |
| Library paths | One or more directories the app may scan and modify. |
| Naming format/template | Select the built-in format or define a custom path template. |
| Series grouping | Organize known series as `Author/Series/1 - Title`. |
| Auto-fix | Automatically apply eligible fixes; disabled by default. |
| Protect author changes | Require review for drastic author changes. |
| Trust the Process | Allow the verification chain to auto-verify more drastic changes; use carefully. |
| Scan interval/batch/rate limit | Control background scans and provider request pacing. The default request limit is 200/hour; Settings allows 10–500/hour. |
| Ebook management | Opt in to ebook organization and choose merge/separate mode. ISBN extraction is available for supported ebook files. |

## Naming templates

Custom templates support fields including:

`{author}`, `{author_first}`, `{author_last}`, `{author_lf}`, `{author_fl}`, `{title}`, `{series}`, `{series_num}`, `{series_num.pad(N)}`, `{narrator}`, `{year}`, `{edition}`, `{variant}`, `{language}`, `{lang_code}`, `{lang_flag}`, `{asin}`, and `{ripper}`.

Example:

```text
{author}/{series}/{series_num} - {title}
```

Missing fields are removed and the path is sanitized before use. A separate standalone template can be supplied for books without series information. Ripper/release tags can be configured when they should be preserved.

## Language and UI

The app can preserve a book's original language, prefer the configured language, or add language tags. Tag formats include full names, ISO codes, bracketed codes/names, and flags; positions include before/after title, subfolder, and top-level folder. Series language overrides and multi-language book metadata are managed in Settings.

The interface language and visual theme are independent of book metadata language.

## AI and metadata providers

The metadata lookup chain can use Skaldleita/BookDB, Audnexus, OpenLibrary, Google Books, and Hardcover. The audio identification and text verification chains are configurable.

AI choices are:

- Gemini
- OpenRouter
- Ollama
- llama.cpp or another OpenAI-compatible server

Gemini/OpenRouter and any provider that requires credentials use secrets stored server-side. Ollama and compatible local servers can run without a key. Model lists are loaded from provider endpoints when available; a model ID can also be entered manually. In Docker, `localhost` in a provider URL means the container, not the host.

### Skaldleita access (beta.168 on `develop`)

No signup is required for the default hosted Skaldleita service. When
`bookdb_api_key` is empty, Library Manager selects its bundled shared credential
before sending the request. Shared access is limited to 300 requests/hour per
source IP. A personal key is optional, allows 300 requests/hour per key, and is
never retried with the shared key after a rejection. Audio identification also
allows 10 uploads/minute per source IP and 100 GPU jobs/hour per authenticated
caller.

Every protected route receives signed client/version headers. The hosted service
requires Library Manager `0.9.0-beta.168` or newer because beta.168 is the first
Docker/Unraid build that signs the real version from the `python app.py`
entrypoint. Source blocks, minimum-version policy, and signature checks run
before either credential is authorized. `401`/`403` responses are terminal for
protected metadata/audio workflows until restart or explicit personal-key
replacement/removal; Settings validation reports rejection without arming that
state. `429` follows the server `Retry-After` delay.

Custom/self-hosted Skaldleita deployments must set
`SKALDLEITA_LM_PUBLIC_KEY` to the matching bundled credential. If it is absent,
shared access is disabled even when the Library Manager client is beta.168+.

![Optional personal key and no-signup shared access](images/skaldleita-shared-access-settings.png)

## Watch folder

Watch mode monitors a separate folder and can move organized items to the configured output folder (or the first library path). It can optionally use hard links, but hard links require the source and destination to be on the same filesystem. Configure an age delay so files are not processed while still downloading.

[PR #302](https://github.com/deucebucket/library-manager/pull/302), merged into `develop` for beta.162, adds these opt-in Watch Folder settings:

| Setting | Default | Purpose |
| --- | --- | --- |
| Verified Pre-sort | Off | Plan multi-book splits, multipart folder merges, and redundant-folder flattening before ingestion. |
| Auto-apply high-confidence plans | Off | Apply only fully assigned high-confidence plans without review. |
| Skaldleita fingerprints | On | Assign ambiguous audio files by content; repeated book identities stay grouped. |
| Settle time | 300 seconds | Require every source file and directory to remain unchanged before planning. |

The Pre-sort page retains complete mappings and receipts. Medium-confidence bundles, unassigned companions, symlinks, collisions, incomplete fingerprint assignments, and active overlapping handoffs never auto-apply. Multi-folder flatten candidates are blocked because they may contain separate books. These settings and routes are available on `develop` but are not yet in a published release.

## Video and music beta settings

The `develop` branch adds these opt-in media settings:

| Setting | Default | Purpose |
| --- | --- | --- |
| Enable Movies | Off | Show Movie sections in the read-only Plex reconciliation dashboard. |
| Enable TV | Off | Show TV sections in the read-only Plex reconciliation dashboard. |
| Plex database path | Empty | Absolute path to the Plex SQLite catalogue used for reconciliation. |
| `music_library_roots` | Empty list | Advanced API configuration mapping opaque root IDs to absolute music roots. |

Movie and TV toggles do not grant move authority. The browser dashboard reports bounded, section-relative stranded and phantom findings; it does not receive the organization signing secret. See [[Video Libraries|Video-Libraries]].

The music inspection route reads tags and filesystem evidence only. For a smaller deployment boundary, `read_only_music_service.py` exposes it as a separate loopback-only service. The video move service is also separate and requires a signed, one-use approval plan. See [[Music Inspection API|Music-Inspection-API]] and [[Video Organization API|Video-Organization-API]].

## Metadata embedding

When enabled, verified metadata is written to supported audio tags (MP3, M4B/M4A/AAC, FLAC/Ogg/Opus, and WMA). Managed fields can be overwritten according to Settings. The default sidecar backup is `.library-manager.tags.json` in each book folder.

## Hooks and extensions

Post-processing hooks can run a command or webhook after a successful rename. Custom HTTP layers are configured in the Plugins/Integrations area. Drop-in Python plugins are installed under `/data/plugins` in Docker (or the configured plugin directory for direct installs); see the repository's `examples/plugins/README.md` for the manifest and API.

## Backups and recovery

**Settings → Pipeline → Backup & Restore** can download a ZIP containing available configuration/database files and restore a ZIP. Before restore, the app creates a timestamped pre-restore backup. Restart after restoring.

Apply-fix operations are recorded in history and can be undone. The beta.161 #300 work merged into `develop` through [PR #301](https://github.com/deucebucket/library-manager/pull/301) additionally records source, destination, and rollback inventories with SHA-256 file hashes in `file_operations` and `file_operation_inventory`; the History page exposes a receipt badge and inventory modal for operations that have a receipt. This behavior remains unreleased until a release is published.
