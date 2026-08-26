# Installing the Development Version on Windows

The `develop` branch contains unreleased changes. Use it for testing or contributing, not for an unattended production library.

## Prerequisites

- [Git for Windows](https://git-scm.com/download/win)
- [Python 3.9 or newer](https://www.python.org/downloads/) (select **Add Python to PATH**)

## Install

In PowerShell:

```powershell
git clone https://github.com/deucebucket/library-manager.git
cd library-manager
git switch develop
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Browse to `http://localhost:5757`.

At the 2026-08-26 documentation audit, `develop` reports `0.9.0-beta.167`. It includes the verified apply-fix and pre-sort receipts plus the current read-only Movie/TV reconciliation foundation. It remains unreleased; check `APP_VERSION` and the current release notes after updating rather than relying on this snapshot.

## Update the checkout

```powershell
git switch develop
git pull --ff-only origin develop
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Stop the old process before restarting. Keep the data directory and audiobook paths backed up.

## Switch to stable

```powershell
git switch main
git pull --ff-only origin main
```

Use a tagged release when you need a pinned version.

## Common Windows problems

- **Python/Git not recognized:** reopen PowerShell after installation or use the full executable path.
- **Execution policy blocks activation:** run the venv's Python directly (`.\.venv\Scripts\python.exe app.py`) or use an approved local execution-policy setting.
- **Port 5757 is busy:** stop the conflicting process or set a different host/container port when using Docker.
- **Access denied:** grant the Windows account running the app read/write access to the audiobook and data directories.
