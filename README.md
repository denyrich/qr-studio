# QR Studio — Syntax Hacks 2026

A free, private QR code generator that runs entirely in the browser.
Generate QR codes for **WiFi login, links, text, contacts (vCard) and email** —
no sign-up, no server, no data leaves the device.

Built for **Syntax Hacks 2026** (free online hackathon — build anything, ship a link).
Deadline: **18 January 2027, 05:00 WIB**. Not submitted yet — submission/video is handled by Deny.

## What it does

- **📶 WiFi tab** — SSID + password + security (WPA/WEP/Open) + hidden-network flag.
  Generates the standard `WIFI:T:...;S:...;P:...;;` payload, so guests scan and join
  without typing the password. Great demo: point a phone camera at it.
- **🔗 Link tab** — any URL (auto-adds `https://` if missing).
- **📝 Text tab** — any plain text (notes, promo codes, messages).
- **👤 Contact tab** — builds a vCard 3.0; scanning saves the contact to the phone.
- **✉️ Email tab** — `mailto:` with pre-filled subject + body.
- **Customise** — size (256 / 512 / 1024 px), error-correction level, code/background colours.
- **Download PNG** — one click, named `qr-code-<type>.png`.
- **Copy text** — copies the raw QR payload.
- **Recent codes** — last 8 payloads saved in `localStorage`; click one to reload it.

## How to run

No build step, no backend, no install. Any of these works:

```bash
# Option 1 — just open it
open index.html            # or double-click the file in your file manager

# Option 2 — local server (recommended, avoids file:// quirks)
cd syntax-hacks-2026
python3 -m http.server 8000
# then open http://localhost:8000
```

Requires internet once for the QR library CDN
(`https://cdn.jsdelivr.net/npm/qrcode-generator@1.4.4/qrcode.min.js`).
If the CDN is unreachable the app shows an error instead of a broken code.

## Demo steps (60 seconds)

1. Open the app. The **WiFi** tab is selected by default.
2. Type a network name, e.g. `MyHomeWiFi`, password `coffee123`, leave WPA.
3. The QR code appears live on the right as you type.
4. Point a phone camera at it — the phone offers to join that WiFi network.
5. Switch to the **Link** tab, type `example.com` → QR updates → scan opens the site.
6. Switch to **Contact**, fill in a name + phone → scan saves the contact.
7. Change the size to 1024 and the colour, then **Download PNG**.

## Tech

- Single `index.html` — HTML + CSS + vanilla JS, zero framework.
- QR encoding: [`qrcode-generator`](https://github.com/kazuhikoarase/qrcode-generator) v1.4.4 via jsDelivr CDN.
- State: `localStorage` only (recent-code history). No cookies, no analytics, no tracking.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `README.md` | This file |

## Limitations / known notes

- Needs the CDN for the QR library (no vendored copy yet — easy follow-up: download
  `qrcode.min.js` next to `index.html` and point the `<script>` at it for full offline use).
- QR codes have a data limit; very long text shows a friendly "shorten it" error.
- WiFi QR only works on phones whose camera app supports WiFi QR (most modern Android/iOS do).
