# Extension Suite & Brand Guide (`help.md`)

This document outlines the architecture, mascot lineup, and AI instructions for maintaining and expanding the static Cloudflare Pages site across all extensions.

## 1. Brand & Mascot Lineup

All extensions follow a **local-first, zero-telemetry** philosophy, paired with distinct animal mascots that scale from **Standard** (free/baseline) to **Pro** (advanced/paid).

| Extension | Tier | Mascot | Accent Direction | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **WA Workspace** | Standard | Elephant (with hat) | Teal / Slate | Local-first WhatsApp Web group participant & chat export (Excel/PDF) |
| **WA Workspace Pro** | Pro | Mammoth (gold-accented) | Gold / Deep Teal | Advanced WhatsApp workflows, bulk exports, timed Pro pass |
| **YT Helper** | Standard | Lion | Amber / Charcoal | Local-first YouTube helper & organizer |
| **YT Helper Pro** | Pro | Majestic Lion | Royal Gold / Obsidian | Advanced YouTube productivity & Pro features |

*(Future extensions can be added directly to this table with their own mascot and folder.)*

---

## 2. Target Cloudflare Pages Folder Structure

Keep shared styling in the root and isolate each extension's docs/legal pages in its own subfolder so URLs stay clean and easy to pass to Chrome Web Store reviewers.

```text
cloudflare-site/
├── index.html              # Suite hub (links to all extensions & mascots)
├── style.css               # Shared stylesheet (themes via CSS classes)
├── help.md                 # This guide
├── assets/
│   └── mascots/            # elephant.png, mammoth.png, lion.png, lion-pro.png
├── wa-standard/
│   ├── index.html
│   ├── privacy.html
│   ├── support.html
│   └── terms.html
├── wa-pro/
│   ├── index.html
│   ├── privacy.html
│   ├── support.html
│   └── terms.html
├── yt-helper/
│   ├── index.html
│   ├── privacy.html
│   ├── support.html
│   └── terms.html
└── yt-helper-pro/
    ├── index.html
    ├── privacy.html
    ├── support.html
    └── terms.html
```

---

## 3. Copy-Paste Prompt for AI Assistants

Copy everything inside the quote block below whenever you want an AI to expand or modify this site for a new extension or tier:

> Read `help.md` and the current HTML/CSS files in this folder.
> Refactor this static Cloudflare Pages site into a scalable multi-extension suite without adding any build tools or external frameworks:
> 1. **Root Hub (`index.html`)**: Turn the root `index.html` into a clean showcase hub listing the creator, the local-first philosophy, and cards for all four extensions in `help.md`:
>    * **WA Workspace (Standard)** — Elephant mascot
>    * **WA Workspace Pro** — Gold-accented Mammoth mascot
>    * **YT Helper (Standard)** — Lion mascot
>    * **YT Helper Pro** — Majestic Lion mascot
> 2. **Per-Extension Subfolders**: Create matching `index.html`, `privacy.html`, `support.html`, and `terms.html` pages inside `wa-standard/`, `wa-pro/`, `yt-helper/`, and `yt-helper-pro/`. Use relative links (`../style.css`, `../index.html`) so everything deploys cleanly on Cloudflare Pages.
> 3. **Shared Theming (`style.css`)**: Keep one shared `style.css` using CSS custom properties (`--accent`, `--accent-soft`) with lightweight body theme classes (`.theme-wa`, `.theme-wa-pro`, `.theme-yt`, `.theme-yt-pro`) so each extension keeps a consistent layout with its own mascot accent color.
> 4. **Store Review Compliance**: Ensure every extension's `privacy.html` explicitly reflects its local-first, zero-telemetry architecture and lists only the permissions that extension actually uses. Leave clean `<img>` slots pointing to `../assets/mascots/` for each mascot.
