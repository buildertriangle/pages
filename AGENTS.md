# Agent Rules: Local-First Extension Suite Website

You are building and maintaining a static, zero-build Cloudflare Pages website for a suite of local-first Chrome extensions. Follow these rules strictly on every change.

## 1. Architecture & File Structure
- Keep it pure HTML and CSS—no build steps, bundlers, React, or external CSS frameworks.
- Keep one shared stylesheet in the root (`style.css`) using CSS custom properties and body theme classes:
  - `.theme-wa` (WA Workspace Standard — Elephant)
  - `.theme-wa-pro` (WA Workspace Pro — Mammoth)
  - `.theme-yt` (YT Helper Standard — Lion)
  - `.theme-yt-pro` (YT Helper Pro — Royal Lion)
- Keep each extension in its own subfolder with 4 pages: `index.html`, `privacy.html`, `support.html`, and `terms.html`:
  - `wa-standard/`
  - `wa-pro/`
  - `yt-helper/`
  - `yt-helper-pro/`
- Use relative links (`../style.css`, `../index.html`, `../assets/mascots/...`) everywhere so the site deploys cleanly on Cloudflare Pages.
- Do NOT delete or break existing `privacy.html`, `support.html`, `terms.html`, `_headers`, or `assets/mascots/` files.

## 2. Mascots Everywhere
- Always display all 4 main mascot avatars in the sticky top navbar beside the brand name.
- Always show the matching mascot prominently in the hero section of every extension's `index.html`.
- Include a "Mascot Companions" strip showing the relevant pose files from `assets/mascots/` (e.g., logo, sleep, search, export, shield, guide, roar, run).
- Never use broken image paths; always verify filenames match what is inside `assets/mascots/`.
- Keep mascot styling crisp (`object-fit: contain`) with transparent backgrounds.

## 3. Tone, Story & Honest Pricing (CRITICAL)
- Include **The Triangle Builder Story** on the root `index.html`:
  1. **The Club Problem:** Built WA Workspace as a student to sort WhatsApp group participants and event lists for a college club—then thought, *"Hey, if I can solve this here, why not make it for everyone?"*
  2. **The Focus Problem:** Always getting distracted on YouTube while studying as a student, which led to building YT Helper.
  3. **Built with Gemini:** Used Gemini to help build the code, debug edge cases, and design the low-poly animal mascots.
- **No over-promising:** Never invent fixed launch dates, fake countdowns, or unconfirmed prices.
- Mark **WA Workspace Standard** as the **Free** baseline.
- Mark **WA Workspace Pro**, **YT Helper**, and **YT Helper Pro** as **Coming Soon / TBA / Will Come** with honest copy (e.g., exploring optional timed access passes, no promises until tested and live).

## 4. Chrome Web Store Compliance
- Every `privacy.html` must clearly reflect a **local-first, zero-telemetry** architecture:
  - No external developer servers or outbound data uploads
  - No analytics, tracking pixels, or cookies
  - Local browser storage only, with clear instructions to delete data by clearing settings or uninstalling
- List only the exact permissions used by that extension.
- Keep "Not affiliated with WhatsApp, Meta, YouTube, or Google" disclaimers in every footer and `terms.html`.

## 5. Quality Checks Before Finishing
- Confirm all internal links and `<img>` `src` paths resolve cleanly.
- Ensure mobile responsiveness (clean grid wrapping, readable typography, no horizontal overflow).
- Keep layouts clean and editorial—avoid clutter or heavy dark/gothic color schemes.
