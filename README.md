# The Lab Rack — Link Hub

A single page link hub for **[thelabrack.com](https://thelabrack.com)** a lightweight, self hosted alternative to Linktree/LinkStack, styled to look like an actual rack mounted server chassis.

![status](https://img.shields.io/badge/status-active-a4e02a) ![pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-181717)

---

## About

The Lab Rack is a homelab / self hosting content project. This repo is the landing page that points visitors at every channel YouTube, Twitch, X, Discord, GitHub, etc. — from one central, on brand link.

Instead of a generic list of buttons, each link is styled as a **1U rack-mounted faceplate**: mounting ears with screws, vent slits, PWR/ACT status LEDs, and RJ45-style port jacks. The whole page is meant to look like a small server rack, not a template.

No backend, no database, no build step it's a static HTML/CSS page that GitHub Pages serves directly.

## Live Site

**https://thelabrack.com**

## Tech Stack

- Plain HTML + CSS (single file, no framework, no build process)
- Google Fonts: [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (headers/UI/labels) and [Inter](https://fonts.google.com/specimen/Inter) (body text)
- Hosted on **GitHub Pages**
- DNS managed through **Porkbun**

## Project Structure

```
.
├── index.html              # the entire site — markup, styles, and links
├── assets/
│   └── logo_transparent.png   # logo, background removed, cropped to content
├── CNAME                   # tells GitHub Pages to serve this at thelabrack.com
└── README.md
```

## Editing the Links

All content lives in `index.html` there's no CMS or config file. Each channel is one `.unit` block inside the `<div class="rack">` container:

```html
<a class="unit" href="https://youtube.com/@thelabrack" target="_blank" rel="noopener">
  <span class="ear"></span>
  <span class="faceplate">
    <span class="vents"><span></span><span></span><span></span></span>
    <span class="unit-id">U1</span>
    <span class="unit-label">YouTube</span>
    <span class="leds">
      <span class="led-stack"><span class="led led-pwr"></span><span class="led-tag">PWR</span></span>
      <span class="led-stack"><span class="led led-act"></span><span class="led-tag">ACT</span></span>
    </span>
    <span class="ports"><span class="port"></span><span class="port"></span></span>
    <span class="unit-arrow">›</span>
  </span>
  <span class="ear"></span>
</a>
```

To add a new channel: copy a whole `.unit` block, update the `href` and the text inside `.unit-label`, and bump the `.unit-id` to the next `U` number.

To remove a channel: delete its `.unit` block entirely.

## Local Preview

No build tools required — just open the file directly in a browser:

```bash
open index.html      # macOS
xdg-open index.html  # Linux
```

Or serve it locally if you want it on `localhost`:

```bash
python3 -m http.server 8000
```

## Deployment

This site deploys automatically via **GitHub Pages**:

1. Push changes to the `main` branch
2. GitHub Pages rebuilds and serves from the repo root
3. The `CNAME` file tells GitHub to respond to `thelabrack.com` instead of the default `*.github.io` URL

DNS is configured at Porkbun with:
- 4 **A records** on the root domain pointing to GitHub Pages' IPs
- 1 **CNAME record** on `www` pointing to `jcnichols22.github.io.`

## Brand Assets

Colors, fonts, and logo usage guidelines for this project are documented separately in **The Lab Rack Brand Guide** (not included in this repo).

Quick reference:

| Token | Hex |
|---|---|
| Signal Lime (primary accent) | `#A4E02A` |
| Dim Lime (secondary accent) | `#6E9A1F` |
| Rack Navy (background) | `#0D1017` |
| Panel Charcoal (surface) | `#161A24` |
| Off White (primary text) | `#F2F5F9` |
| Muted Slate (secondary text) | `#7C8598` |