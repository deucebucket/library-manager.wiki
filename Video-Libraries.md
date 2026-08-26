# Video Libraries (Development Beta)

Library Manager's `develop` branch can independently enable Movie and TV reconciliation. This is an additive beta feature: audiobook-only users can leave both managers off and will not see the Video navigation item.

## What the dashboard does

The `/video` dashboard reads a configured Plex SQLite catalogue and compares each enabled Plex section with the files under that section's recorded roots. It reports:

- **Stranded files:** present on disk but not indexed by Plex.
- **Phantom files:** indexed by Plex but absent from disk.

Results are limited to 500 findings of each type and display paths relative to the configured Plex section. Movie and TV sections are gated independently.

## Enable reconciliation

On `develop`, open **Settings → Library → Video Libraries**:

1. Enable Movies, TV, or both.
2. Enter an absolute path to a Plex SQLite catalogue that the Library Manager process can read.
3. Save Settings and open **Video** from the navigation bar.
4. Select an enabled Plex section to run reconciliation.

An unavailable or invalid catalogue fails closed. The dashboard does not interpret a database error as a successful zero-result scan.

## Safety boundary

The browser dashboard is read-only. Its blueprint receives no move adapter, move route, or capability secret. Enabling Movie or TV reconciliation therefore does not enable file moves.

The experimental move coordinator is a separate loopback-only service described in [[Video Organization API|Video-Organization-API]]. It currently accepts movie-length Movie moves only, requires an HMAC-bound one-use approval, verifies Radarr and Jellyfin postconditions, and records privacy-bounded receipts. It is not started by `python app.py` or the maintained compose file.

## Development status

The foundation was integrated across beta.164–167 on `develop`. Current components include deterministic naming, a TMDb/ffprobe identification slice, Plex file reconciliation, the read-only dashboard, and the separately verified organization contract. Live deployment acceptance and a reviewed UI-to-service approval handoff remain follow-up work. These features are not in `main` beta.157.
