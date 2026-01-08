# Visual Walkthrough

A guide to Library Manager's interface and setup process.

---

## First Launch: The Setup Wizard

When you first open Library Manager with no configuration, you'll see a **Setup Wizard** that walks you through initial setup in 6 steps:

### Step 1: Welcome
A friendly introduction explaining what the app does. Just click **"Get Started"** to begin.

### Step 2: Library Paths
Tell the app where your audiobooks live:
- **Docker users:** Enter `/audiobooks` (maps to your mounted volume)
- **Direct install:** Enter the actual path like `/mnt/audiobooks` or `D:\Audiobooks`
- Click **"Check Path"** to verify it's valid before continuing

### Step 3: Media Type
Choose what you're organizing:
- **Audiobooks only** (default)
- **Ebooks only**
- **Both** - manages audiobooks and ebooks together

### Step 4: AI Provider
How should the app identify your books?
- **OpenRouter (Free)** - Works immediately, may have rate limits
- **Google Gemini** - Fast and accurate, needs free API key
- **Ollama (Local)** - Runs AI on your own computer

### Step 5: Safety Settings
Control how automated the fixes are:
- **Auto-Apply Fixes** - OFF = review everything, ON = auto-fix safe changes
- **Approval for Author Changes** - Recommended ON to catch mistakes

### Step 6: Review & Finish
Confirm your choices and click **"Complete Setup"** to start scanning your library.

> **Note:** The wizard only appears for fresh installs. Existing users skip straight to the Dashboard.

---

## The Dashboard

After setup (or for existing users), you land on the **Dashboard**:

**What you'll see:**
- 📦 **Total Books** - How many books are in your library
- 📋 **In Queue** - Books waiting for AI identification
- ✅ **Fixed** - Successfully renamed books
- ⏳ **Pending Fixes** - Suggested changes waiting for your approval
- 📜 **Recent Activity** - Latest 15 processing results
- ⚙️ **Current Configuration** - Quick view of your settings

---

## The Library Page

Click **Library** in the navigation menu to see all your books.

**Filter tabs across the top:**
| Tab | What it shows |
|-----|--------------|
| All | Every book in your library |
| Pending | Fixes waiting for approval |
| Orphans | Loose files needing organization |
| Queue | Books being processed by AI |
| Fixed | Successfully renamed |
| Verified | Confirmed correct (no changes needed) |
| Errors | Processing failures |
| Attention | Needs manual review |
| Locked | Won't be auto-processed |

**Action buttons:**
- 🔍 **Scan Library** - Find new/changed books
- ▶️ **Process Queue** - Run AI identification
- ✅ **Apply All Pending** - Batch-apply suggested fixes

**Per-book actions:**
- ✏️ Edit - Manually correct metadata
- ✓ Apply - Accept the suggested fix
- ✗ Dismiss - Reject the suggestion

---

## Settings Page

Five tabs covering all configuration:

### 📁 Library Tab
- **Library Paths** - Folders to scan (one per line)
- **Folder Naming** - Format template (Audiobookshelf, Plex, custom)
- **Series Grouping** - Put series in `Author/Series/# - Title/` format
- **Watch Folder** - Auto-process new downloads from a folder
- **Ebook Management** - Enable/disable ebook handling

### 🤖 AI Setup Tab
- **AI Provider** dropdown - OpenRouter, Gemini, or Ollama
- **API Key** field - Your key for the selected provider
- Model selection (for providers with multiple models)

### 🛡️ Safety Tab
- **Auto-Apply Fixes** - Toggle automatic renaming
- **Require Approval for Author Changes** - Block drastic changes

### ⚙️ Processing Tab
- Batch sizes, intervals, and processing options

### 🔧 Advanced Tab
- Database tools, backup/restore, debug options

---

## Typical Workflow

```
1. First run     → Wizard guides setup
2. Dashboard     → See library overview
3. Library       → "Scan Library" to find books
4. Library       → "Process Queue" to identify them
5. Library       → Review "Pending", apply good fixes
6. Repeat        → As you add books, scan & process
```

---

## Quick Tips

| Tip | Why |
|-----|-----|
| Start with Auto-Fix OFF | Review results until you trust them |
| Check Pending tab regularly | See what changes are suggested |
| Use Watch Folder | Automate new downloads |
| Look at Errors tab | Find processing problems |
| Backup before big changes | Settings → Advanced → Backup |

---

## See Also

- [[Complete Beginner's Guide]] - Installation from scratch
- [[Configuration]] - Every setting explained
- [[How It Works]] - The metadata pipeline
- [[FAQ]] - Common questions
