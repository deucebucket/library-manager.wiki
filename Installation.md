# Installation

Library Manager runs as a Docker container or directly from Python. Docker is usually easiest for a server or NAS; Python is useful for local development.

## Docker (recommended)

Use the maintained compose file:

```bash
git clone https://github.com/deucebucket/library-manager.git
cd library-manager
# Edit docker-compose.yml and replace the host audiobook path.
docker compose up -d
```

Open `http://localhost:5757`. The host directory must be mounted into the container; use the right-hand container path (normally `/audiobooks`) in Library Manager Settings. See [[Docker Setup]].

## Python

Python 3.9 or newer is recommended (the current Docker image uses Python 3.11).

```bash
git clone https://github.com/deucebucket/library-manager.git
cd library-manager
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Open `http://localhost:5757`.

## First run

1. Complete the setup wizard.
2. Add one or more library paths visible to the process.
3. Choose an AI provider and configure its model/endpoint. Gemini and OpenRouter need provider credentials; Ollama and other OpenAI-compatible servers can be self-hosted.
4. Review the safety settings. Keep automatic fixing disabled until you have reviewed suggestions.
5. Scan the library, review the queue, then apply selected fixes.

Settings and the SQLite database are stored in the data directory. Docker users should persist `/data`; direct installs use the app data directory selected by the configuration module.

On Library Manager `0.9.0-beta.168` or newer, the default hosted Skaldleita
metadata/audio service does not require signup. It uses a bundled credential
limited per source IP when no personal key is saved. A custom/self-hosted
Skaldleita deployment must set `SKALDLEITA_LM_PUBLIC_KEY` to the matching
bundled credential or shared access is disabled. Saved personal values live in
`secrets.json`; Settings does not render them back to the browser and the app
does not log them. Provider credentials are still required for hosted AI
services when their provider requires them.

## Stable and development versions

Use `main` (the `:latest` image) for stable deployments. `develop` holds work that has not been released yet and may change. As of the 2026-12-15 release, `main` reports beta.192. That release includes the beta.164–167 video/music foundations and beta.168 no-signup Skaldleita access. Builds older than beta.168, including the previous release beta.157, are refused by Skaldleita.

`python app.py` and the maintained compose setup start the main web application only. The advanced [[Music Inspection API|Music-Inspection-API]] and [[Video Organization API|Video-Organization-API]] are separate loopback services with separate configuration and are not enabled by the normal application startup.

## Running as a service

For Linux, run the Python command under a dedicated service account with a working directory containing the checkout. Ensure that account can read and write the configured library and data paths. Docker users should use `restart: unless-stopped` in compose.

Direct systemd installs should also install the checked-in
`systemd/library-manager-memory.conf` as
`/etc/systemd/system/library-manager.service.d/20-memory.conf`, then run
`sudo systemctl daemon-reload` and restart the service. It sets a 2G reclaim
threshold, a 4G cgroup hard limit, and a 1G swap ceiling. Beta.163 also bounds
each production ffmpeg command to a 2 GiB POSIX address space and audio-only
streams. Raise these defaults only after measuring a workload that needs it.
