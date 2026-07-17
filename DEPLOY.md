# Putting softlight.app live (≈20 minutes, $14/year total)

## 1 · Buy the domain
Cloudflare Registrar (dash.cloudflare.com → Domain Registration) or
namecheap.com → register **softlight.app**. Note: .app domains are
HTTPS-only by design — GitHub Pages handles the certificate for free.

## 2 · Create the repo
1. github.com → New repository → name it `softlight-site` (public).
2. Upload everything in this folder (index.html, nur/, CNAME) —
   drag-and-drop onto the repo page works, no git needed.

## 3 · Turn on Pages
Repo → Settings → Pages → Source: "Deploy from a branch" → `main`, `/ (root)`.
A minute later the site is live at `https://<username>.github.io/softlight-site/`.

## 4 · Connect the domain
1. Repo → Settings → Pages → Custom domain → `softlight.app` → Save.
   (The CNAME file in this folder keeps this setting sticky.)
2. At your registrar's DNS panel, add these records:

   | Type  | Name | Value |
   |-------|------|-------------------------|
   | A     | @    | 185.199.108.153 |
   | A     | @    | 185.199.109.153 |
   | A     | @    | 185.199.110.153 |
   | A     | @    | 185.199.111.153 |
   | CNAME | www  | `<username>.github.io` |

   (On Cloudflare: set these records to "DNS only" — grey cloud, not orange.)
3. Back in GitHub Pages settings, tick **Enforce HTTPS** once the
   certificate check passes (can take up to an hour).

## 5 · The URLs Apple needs
- Privacy Policy: `https://softlight.app/nur/privacy/`
- Terms of Use:   `https://softlight.app/nur/terms/`
- Support URL:    `https://softlight.app/nur/`
- Marketing URL:  `https://softlight.app/nur/` (optional field)

PaywallView.swift already links to these exact addresses.

## 6 · When Nūr goes live
In `nur/index.html`, replace the `href="#"` on the "Coming to the App Store"
button with your real App Store link, and change the button text to
"Download on the App Store". Future apps: copy the `nur/` folder pattern —
each app gets `/appname/`, `/appname/privacy/`, `/appname/terms/`.

## Suggested upgrade later (not needed now)
An email at your domain (hello@softlight.app) looks better than gmail on
legal pages. Cloudflare Email Routing forwards it to your gmail for free.
Then swap the mailto: links in all four pages.
