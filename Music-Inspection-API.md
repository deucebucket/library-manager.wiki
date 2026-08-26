# Music Inspection API (Advanced Development Beta)

`POST /api/v1/music/inspect` is a read-only identity and filesystem-evidence surface. It does not search metadata providers, write tags, rename files, organize a library, run hooks, or grant move authority.

## Scope and request identity

Configure `music_library_roots` as opaque IDs mapped to absolute local paths. A request names an opaque root, a normalized relative album path, and stable MusicBrainz/Lidarr identifiers. Titles alone are not treated as identity.

The scanner rejects traversal, symlinks, mount/device changes, file replacement, unsupported request schemas, and scans exceeding 500 supported audio files. Responses expose root-relative paths and opaque subjects, not the configured host root.

All five request identity keys are required by the schema; use an empty string when a value is unknown. At least one stable identifier must be present:

- `musicbrainz_artist_id`
- `musicbrainz_album_id`
- `musicbrainz_release_group_id`
- `lidarr_foreign_artist_id`
- `lidarr_foreign_album_id`

## Result states

- `complete` means every supported file has readable tags, stable identity, consistent album identity, truthful technical evidence, and a match to the supplied identity.
- `partial` means evidence is missing, conflicting, or unknown. Codecs are not inferred from filename extensions.
- `unavailable` means the request is invalid or the filesystem cannot be inspected safely.

These are observations only. None authorizes a later mutation.

## Narrow loopback service

`read_only_music_service.py` provides the smallest production adapter. It binds only to `127.0.0.1`, uses port `5758` by default, and exposes only `GET /health` plus the inspection POST. Configure one root through `LM_MUSIC_ROOT_ID` and `LM_MUSIC_ROOT_PATH`; `PORT` may override the loopback port.

The service does not import the main Flask application. `PUT`, `PATCH`, `DELETE`, organization, rename, apply, undo, hook, plugin, and UI routes are absent. It is not started by `python app.py` or the maintained compose file.
