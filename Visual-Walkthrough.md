# Visual Walkthrough

A visual guide to Library Manager's setup wizard and interface.

---

## First Launch: The Setup Wizard

When you first open Library Manager with no configuration, you'll see a **Setup Wizard** that guides you through setup in 6 steps.

> **Note:** The wizard only appears for fresh installs. Existing users skip straight to the Dashboard.

---

### Step 1: Welcome

![Welcome](https://raw.githubusercontent.com/deucebucket/library-manager/develop/docs/screenshots/wizard-1-welcome.png)

A friendly introduction showing the 3-step process: **Scan → Identify → Fix**. Click **"Get Started"** to begin.

---

### Step 2: Library Paths

![Library Paths](https://raw.githubusercontent.com/deucebucket/library-manager/develop/docs/screenshots/wizard-2-paths.png)

Tell the app where your audiobooks are stored:
- **Docker users:** Enter `/audiobooks` (maps to your mounted volume)
- **Direct install:** Enter the actual path like `/mnt/audiobooks` or `D:\Audiobooks`

You can add multiple paths. Each is validated before you continue.

---

### Step 3: Media Type

![Media Type](https://raw.githubusercontent.com/deucebucket/library-manager/develop/docs/screenshots/wizard-3-media.png)

Choose what you're organizing:
- **Audiobooks Only** - MP3, M4B, and other audio files (default)
- **Ebooks Only** - EPUB, PDF, MOBI files
- **Both** - Manage audiobooks and ebooks together

---

### Step 4: AI Provider

![AI Provider](https://raw.githubusercontent.com/deucebucket/library-manager/develop/docs/screenshots/wizard-4-ai.png)

How should the app identify your books?
- **Free Cloud AI** (Recommended) - Works immediately, may have rate limits
- **Google Gemini** - Fast and accurate, requires a free API key
- **Ollama (Local)** - Run AI on your own computer

---

### Step 5: Safety Settings

![Safety Settings](https://raw.githubusercontent.com/deucebucket/library-manager/develop/docs/screenshots/wizard-5-safety.png)

Control how automated the fixes are:
- **Auto-Fix Mode** - OFF = review everything, ON = auto-fix safe changes
- **Trust the Process** - ON = apply moderate-confidence fixes too

**Tip:** Start with both OFF until you trust the results.

---

### Step 6: Review & Finish

![Review](https://raw.githubusercontent.com/deucebucket/library-manager/develop/docs/screenshots/wizard-6-review.png)

Confirm your settings and click **"Start Scanning!"** to begin organizing your library.

---

## After Setup

Once the wizard completes, you'll land on the **Dashboard** showing:
- Stats cards (Total Books, Queue, Fixed, Pending)
- Recent Activity feed
- Current Configuration summary

From there:
1. Go to **Library** to see your scanned books
2. Click **Process Queue** to identify them
3. Review **Pending** fixes and apply the ones you agree with

---

## See Also

- [[Complete Beginner's Guide]] - Installation from scratch
- [[Configuration]] - Every setting explained
- [[How It Works]] - The metadata pipeline
- [[FAQ]] - Common questions
