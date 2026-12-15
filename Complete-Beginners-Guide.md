# Complete Beginner's Guide

This guide covers the shortest path from a fresh install to a reviewed library. You do not need to understand GitHub, Docker, or Python to use the Docker route.

## Choose an install method

| Method | Best for |
| --- | --- |
| Docker | NAS, server, or the simplest repeatable update path |
| Python | Local use or development |

Start with [[Docker Setup]] if you are unsure.

## Docker in four steps

1. Install Docker Desktop (Windows/macOS) or Docker Engine/your NAS's container manager.
2. Create a persistent data folder and identify the host audiobook folder.
3. In the repository's `docker-compose.yml`, change `/path/to/your/audiobooks` to that host folder. Keep the container side as `/audiobooks`, and keep `./data:/data`.
4. Run:

   ```bash
   docker compose up -d
   ```

Open `http://localhost:5757` (or the server's IP). In Settings, enter `/audiobooks`, not the host path.

## Python in four steps

Install Python 3.9+, then:

```bash
git clone https://github.com/deucebucket/library-manager.git
cd library-manager
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Open `http://localhost:5757`.

## The setup wizard

The wizard asks for:

1. Library paths visible to the app.
2. Audiobooks, ebooks, or both.
3. An AI provider: Gemini, OpenRouter, Ollama, or llama.cpp/OpenAI-compatible.
4. Provider credentials, model, or endpoint as applicable.
5. Safety choices such as automatic fixing and trust mode.

Hosted providers may require their own API keys. A self-hosted provider does not need a hosted key, but it must be reachable from the app; Docker `localhost` refers to the container.

## Your first scan

1. Open the Dashboard and scan the library.
2. Let processing identify candidates.
3. Open the queue and review each suggested path and metadata change.
4. Apply only changes you trust.
5. Check History and use Undo if a completed move needs to be reversed.

Keep automatic fixing disabled for the first run. The app refuses unsafe paths, non-empty destination merges, and known database collisions.

## Backups and moving data

Keep the Docker `/data` mount backed up. **Settings → Pipeline → Backup & Restore** can download a configuration/database ZIP and creates a pre-restore backup before restoring one. These backups do not replace backups of the audiobook files themselves.

The beta.161 apply-fix work, released in beta.192 through [PR #301](https://github.com/deucebucket/library-manager/pull/301) adds durable source/destination/rollback inventories and SHA-256 hashes, with a receipt badge and inventory view on the History page. It is not a substitute for filesystem and hardware backups.

## Updating

For Docker:

```bash
docker compose pull
docker compose up -d
```

For Python:

```bash
git pull
python -m pip install -r requirements.txt
```

Restart the app after updating. Use `main` (the `:latest` image) for stable deployments; `develop` holds work that has not been released yet.

## Help

- [Issues](https://github.com/deucebucket/library-manager/issues) for reproducible bugs
- [Discussions](https://github.com/deucebucket/library-manager/discussions) for questions
- [[Troubleshooting]] for common path, provider, permission, and recovery problems
