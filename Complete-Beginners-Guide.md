# Complete Beginner's Guide

**Never used GitHub or Docker before? This guide is for you.**

This will get you from "I found this project" to "it's running and organizing my audiobooks" - no prior technical knowledge required.

---

## What You're Looking At

You found this project on GitHub. GitHub is just a website where people share code. Think of it like a recipe website, but for software. You don't need to understand the code - you just need to download and run it.

**Library Manager** is a web app that runs on your computer (or NAS). Once running, you access it through your web browser just like any website.

---

## Choose Your Installation Method

| Method | Difficulty | Best For |
|--------|------------|----------|
| **Docker** (recommended) | Easy | Windows, Mac, Linux, NAS (UnRaid, Synology) - simplest updates |
| **Direct Python** | Medium | Any OS - if you're comfortable with command line |

**If you're not sure, use Docker.** It works on Windows, Mac, and Linux, and updates are just one command.

---

## Option 1: Docker Installation (Recommended)

### What is Docker?

Docker is like a shipping container for software. Everything the app needs is packed inside, so it "just works" without you installing a bunch of stuff.

### Step 1: Install Docker

**On Windows:**
1. Download [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Run the installer
3. Restart your computer when prompted
4. Open Docker Desktop and let it start up

**On Mac:**
1. Download [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Drag to Applications folder
3. Open Docker Desktop

**On Linux:**
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in
```

**On Synology:**
1. Open Package Center
2. Search for "Container Manager" (or "Docker" on older DSM)
3. Install it

**On UnRaid:**
- Docker is built-in, you're good to go!

### Step 2: Create the App Folder

Create a folder where Library Manager will store its settings. This can be anywhere:

- **Windows:** `C:\docker\library-manager`
- **Mac/Linux:** `~/docker/library-manager` or `/opt/library-manager`
- **Synology:** `/volume1/docker/library-manager`

### Step 3: Run the Container

**Using Command Line:**

```bash
docker run -d \
  --name library-manager \
  --restart unless-stopped \
  -p 5757:5757 \
  -v /path/to/your/audiobooks:/audiobooks \
  -v /path/to/config/folder:/data \
  ghcr.io/deucebucket/library-manager:latest
```

**Replace:**
- `/path/to/your/audiobooks` with where your audiobooks actually are
- `/path/to/config/folder` with the folder you created in Step 2

**Example (Windows) - run this in PowerShell or Command Prompt:**
```
docker run -d --name library-manager --restart unless-stopped -p 5757:5757 -v "D:\Audiobooks:/audiobooks" -v "C:\docker\library-manager:/data" ghcr.io/deucebucket/library-manager:latest
```

> **Windows tip:** Press `Win + X` then click "Terminal" or "PowerShell" to open a command prompt. Paste the command above (right-click to paste), but change `D:\Audiobooks` to your actual audiobook folder path.

**Example (Linux/Mac):**
```bash
docker run -d --name library-manager --restart unless-stopped -p 5757:5757 -v "/mnt/media/audiobooks:/audiobooks" -v "$HOME/docker/library-manager:/data" ghcr.io/deucebucket/library-manager:latest
```

### Step 4: Open the App

Open your web browser and go to:

**http://localhost:5757**

If you're on a different computer than where Docker is running, replace `localhost` with that computer's IP address (like `http://192.168.1.100:5757`).

---

## Option 2: Direct Python Installation

This runs the app directly without Docker. You need Python installed.

### Step 1: Install Python

**Windows:**
1. Go to [python.org/downloads](https://www.python.org/downloads/)
2. Download Python 3.10 or newer
3. **Important:** Check "Add Python to PATH" during installation

**Mac:**
```bash
brew install python3
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update && sudo apt install python3 python3-pip python3-venv git
```

### Step 2: Download the App

**Easiest way (no git needed):**
1. Go to the [releases page](https://github.com/deucebucket/library-manager/releases)
2. Download the "Source code (zip)" file
3. Extract it to a folder (e.g., `C:\library-manager` on Windows)
4. Open a terminal in that folder:
   - **Windows:** Open the folder in File Explorer, click the address bar, type `cmd`, press Enter
   - **Mac/Linux:** Right-click in folder → "Open Terminal"

**Or with git:**
```bash
git clone https://github.com/deucebucket/library-manager.git
cd library-manager
```

### Step 3: Install Requirements

```bash
pip install -r requirements.txt
```

On some systems you may need `pip3` instead of `pip`.

### Step 4: Run the App

```bash
python app.py
```

Or on some systems:
```bash
python3 app.py
```

### Step 5: Open the App

Go to **http://localhost:5757** in your browser.

---

## First Time Setup (The Wizard)

When you first open Library Manager, you'll see a **Setup Wizard**. This walks you through the basics:

1. **Welcome** - Just click "Get Started"

2. **Library Path** - Tell it where your audiobooks are
   - Docker users: Enter `/audiobooks` (this maps to your real folder)
   - Direct install users: Enter the actual path like `/mnt/audiobooks` or `D:\Audiobooks`

3. **Media Type** - Are you managing audiobooks, ebooks, or both?

4. **AI Provider** - How should it identify your books?
   - **Free (OpenRouter)** - Works out of the box, may have rate limits
   - **Google Gemini** - Fast and free, requires a free API key
   - **Ollama** - Runs AI locally on your computer (advanced)

5. **Safety Settings** - How hands-on do you want to be?
   - Leave "Auto-fix" OFF if you want to approve every change
   - Turn it ON if you trust the app to fix obvious mistakes automatically

6. **Review & Start** - Confirm your settings and start scanning!

---

## Getting an API Key (Optional but Recommended)

The app works without an API key using free models, but getting a Gemini key gives you faster, more accurate results.

### Google Gemini (Free, 1,500 requests/day)

1. Go to [aistudio.google.com](https://aistudio.google.com)
2. Sign in with your Google account
3. Click "Get API Key" in the left sidebar
4. Click "Create API Key"
5. Copy the key and paste it in the wizard

---

## Updating the App

**Docker:**
```bash
docker pull ghcr.io/deucebucket/library-manager:latest
docker stop library-manager
docker rm library-manager
# Then run the docker run command again from Step 3
```

**Direct Python:**
```bash
cd library-manager
git pull
pip install -r requirements.txt
# Restart the app
```

---

## Common Questions

### Where are my settings saved?

- **Docker:** In the `/data` folder you mounted (your config folder)
- **Direct install:** In the same folder as the app

### Can I access it from my phone?

Yes! Use your computer's IP address instead of `localhost`. Example: `http://192.168.1.50:5757`

### It says port 5757 is already in use?

Something else is using that port. Either:
- Stop the other app
- Or change the port: `-p 5758:5757` in the docker command

### The wizard didn't appear?

The wizard only appears for fresh installs. If you already have settings configured, you'll go straight to the dashboard. Go to **Settings** to change configuration.

---

## Getting Help

- **Bug reports:** [GitHub Issues](https://github.com/deucebucket/library-manager/issues)
- **Questions:** [GitHub Discussions](https://github.com/deucebucket/library-manager/discussions)

---

## Next Steps

Once the wizard is complete, you'll see the **Library** page with your scanned books. From there:

1. Click **Process Queue** to let the app identify your books
2. Review the suggested fixes
3. Apply fixes you agree with
4. Repeat until your library is organized!

See [[How It Works]] for details on the metadata pipeline.
