---
name: phone-preview-lab
description: >-
  Use this skill when the user asks to open, serve, preview, customize, or test websites,
  HTML/CSS snippets, or UI mockups inside Phone Preview Lab across 25+ phone and foldable frames.
---

# Phone Preview Lab Skill

Phone Preview Lab is a zero-install, single-file static web studio (`index.html`) for previewing
URLs, custom HTML/CSS code, and design mockups across 25+ phone, tablet, and foldable device frames.

## Project Structure

- `index.html` — Complete self-contained HTML/CSS/JS application (no build step or npm dependencies required).
- `404.html` — Static fallback page.
- `README.md` — Feature summary and supported devices.
- `.agents/skills/phone-preview-lab/scripts/serve.ps1` — Zero-dependency PowerShell static HTTP server for Windows.

## Launching a Local Preview

1. Start the local static HTTP server as a background daemon on Windows PowerShell:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File ".\.agents\skills\phone-preview-lab\scripts\serve.ps1" -Port 8090
   ```

2. Open `http://localhost:8090/` in the browser (or delegate to the browser subagent once Chrome DevTools MCP is connected).

3. Optional query parameters supported by `index.html`:
   - `?url=<encoded-url>` — Preload a target website or local dev server URL (e.g. `http://localhost:3000`).
   - `?device=<device-id>` — Select an initial device frame (e.g. `iphone-duo-open`, `iphone-16-pro`, `galaxy-s25-ultra`, `galaxy-z-fold-open`, `pixel-9-pro`, `ipad-mini`).

## Preview Modes & Troubleshooting

- **Website URL mode**: Best for local dev servers (`http://localhost:PORT`) or sites that allow iframe embedding.
- **HTML / CSS Code mode**: Use when target sites send `X-Frame-Options: DENY` or `Content-Security-Policy: frame-ancestors 'none'`.
- **Upload Mockup mode**: Drag/select PNG, JPG, or WebP exports from Figma, Canva, or Photoshop.
- **Validation**: Verify the server prints `Serving ... at http://localhost:8090/` and responds with HTTP 200 for `/`.
