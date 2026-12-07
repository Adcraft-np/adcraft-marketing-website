# Phone Preview Lab

A free, zero-install multi-device website and UI preview studio for designers and developers.

**Live Website:** https://adcraft-np.github.io/adcraft-marketing-website/

## What You Can Preview

1. **Any Website URL (`http://` or `https://`)**: Paste any live site or local dev server URL (e.g. `http://localhost:3000`) and inspect how it adapts across screens.
2. **Custom HTML / CSS Code**: Paste or upload any `.html` file to render it inside phone frames with zero iframe blocking.
3. **Design Mockups & Screenshots**: Upload any PNG, JPG, or WebP export from Figma, Canva, or Photoshop and scroll it inside real phone frames.

## Included Device Frames (25+)

- **Foldables & Dual-Screen:** iPhone Duo (Unfolded 780x860 with Fold Crease guide & Folded Cover 390x844), Samsung Galaxy Z Fold (Open 717x882 & Cover 344x882), Samsung Galaxy Z Flip (412x915)
- **Apple iPhone:** iPhone 15 / 15 Pro Max, iPhone 16 / 16 Pro / 16 Pro Max, iPhone 17 / 17 Air / 17 Pro Max, iPhone 18 / 18 Pro Max, iPhone SE
- **Samsung Galaxy:** Galaxy S24 / S24 Ultra, Galaxy S25 / S25 Ultra, Galaxy S27 / S27 Ultra
- **Android & Tablet:** Google Pixel 9 Pro, Standard Android (360x800), iPad Mini / Tablet (768x1024), plus Custom Width x Height

## Features

- Instant zero-reload device switching
- Side-by-side comparison mode (e.g. iPhone Duo next to Galaxy S25 Ultra)
- Toggleable Fold Crease guide, Dynamic Island / Punch-Hole chrome, Dark status bar, and Portrait/Landscape rotation
- Live CSS breakpoint readout (`<sm`, `sm`, `md`, `lg`) and Auto Fit zoom
- Shareable preview links (`?url=...&device=iphone-duo-open`)

## Note on Iframe Restrictions

Some websites send `X-Frame-Options: DENY` or `Content-Security-Policy: frame-ancestors 'none'`, which browsers enforce by blocking iframe embedding. Use **HTML / CSS Code** mode or **Upload Mockup** mode to preview restricted designs directly.
