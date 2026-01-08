# Library Manager Wiki

**Smart Audiobook Library Organizer with Multi-Source Metadata & AI Verification**

Welcome! This wiki contains detailed documentation for Library Manager.

## New Here?

**[[Complete Beginner's Guide]]** - Start here if you've never used GitHub or Docker before. Step-by-step instructions from download to running app.

## Quick Links

- [[Installation]] - Get up and running (for technical users)
- [[Docker Setup]] - Docker/UnRaid/Synology guide
- [[Visual Walkthrough]] - See the interface and setup wizard explained
- [[Configuration]] - All settings explained
- [[How It Works]] - Understanding the metadata pipeline
- [[Troubleshooting]] - Common issues and fixes
- [[FAQ]] - Frequently asked questions

## What Is This?

Library Manager automatically fixes messy audiobook folder names using real book databases + AI verification.

**Before:**
```
├── Shards of Earth/Adrian Tchaikovsky/     # Swapped!
├── Boyett/The Hollow Man/                   # Missing first name
├── The Expanse 2019/Leviathan Wakes/       # Year in wrong place
└── Unknown/Mistborn Book 1/                 # No author
```

**After:**
```
├── Adrian Tchaikovsky/Shards of Earth/
├── Steven Boyett/The Hollow Man/
├── James S.A. Corey/Leviathan Wakes/
└── Brandon Sanderson/Mistborn/1 - The Final Empire/
```

## Features

- **50M+ book database** - Search titles, authors, series, years
- **Multi-source metadata** - Audnexus, OpenLibrary, Google Books, Hardcover
- **AI verification** - Gemini or OpenRouter
- **Series grouping** - Audiobookshelf-compatible
- **Custom naming templates** - Build your own folder structure
- **Manual book matching** - Search database when auto-match fails
- **Smart filename cleaning** - Handles YouTube rips and messy downloads
- **Metadata completeness** - See which books need more data
- **Version-aware** - Different narrators/editions get separate folders
- **Backup & restore** - Protect your configuration
- **Undo any fix** - Safe and reversible

## Getting Help

- [GitHub Issues](https://github.com/deucebucket/library-manager/issues) - Bug reports
- [GitHub Discussions](https://github.com/deucebucket/library-manager/discussions) - Questions & ideas
