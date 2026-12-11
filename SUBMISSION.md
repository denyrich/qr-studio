# QR Studio — Syntax Hacks 2026 · Submission Fields

Copy-paste fields for the Syntax Hacks 2026 submission form.
**Status: NOT submitted yet — Deny submits + records the video.**

---

## Title

QR Studio

## Tagline

Free, private QR code generator that runs 100% in your browser — WiFi, links, text, contacts & email, no sign-up, no server.

## Description

QR Studio is a free, privacy-first QR code generator that runs entirely in the
browser — no sign-up, no server, no data ever leaves the device.

**What it does**

- **WiFi tab** — enter SSID + password + security (WPA/WEP/Open) + hidden-network
  flag; generates the standard `WIFI:T:...;S:...;P:...;;` payload, so guests scan
  and join the network without typing the password.
- **Link tab** — any URL (auto-adds `https://` if missing).
- **Text tab** — any plain text (notes, promo codes, messages).
- **Contact tab** — builds a vCard 3.0; scanning saves the contact to the phone.
- **Email tab** — `mailto:` with pre-filled subject + body.
- **Customise** — size (256 / 512 / 1024 px), error-correction level,
  code/background colours.
- **Download PNG** — one click, named `qr-code-<type>.png`.
- **Copy text** — copies the raw QR payload.
- **Recent codes** — last 8 payloads saved in `localStorage`; click one to reload it.

**Why it matters:** every QR tool people use daily sends their WiFi password,
contacts and links to a server. QR Studio does the same job with zero trust
required — the QR is generated on the device, instantly, for free.

## Links

- **Live site:** https://denyrich.github.io/qr-studio/
- **GitHub repo:** https://github.com/denyrich/qr-studio

## Tech stack

- Single `index.html` — HTML + CSS + vanilla JavaScript, zero framework, no build step
- QR encoding: [`qrcode-generator`](https://github.com/kazuhikoarase/qrcode-generator)
  v1.4.4 via jsDelivr CDN
- State: `localStorage` only (recent-code history). No cookies, no analytics, no tracking.
- Hosting: GitHub Pages

## How to use / demo (60 seconds)

1. Open https://denyrich.github.io/qr-studio/ — the **WiFi** tab is selected by default.
2. Type a network name, e.g. `MyHomeWiFi`, password `coffee123`, leave WPA.
3. The QR code appears live on the right as you type.
4. Point a phone camera at it — the phone offers to join that WiFi network.
5. Switch to the **Link** tab, type `example.com` → QR updates → scan opens the site.
6. Switch to **Contact**, fill in a name + phone → scan saves the contact.
7. Change the size to 1024 and the colour, then **Download PNG**.

## Category / track

Open / build anything (free online hackathon).

## Team

Deny Pratama Putra (denyrich) — solo.

---

## Deny's remaining steps (NOT done by the agent)

- [ ] Submit on the Syntax Hacks 2026 platform before **18 January 2027, 05:00 WIB**
      using the fields above (title, tagline, description, links, tech stack, demo).
- [ ] Record + upload the demo video (60-second flow in "How to use / demo" above).
- [ ] Paste the submission confirmation / project URL back here.
