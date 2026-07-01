# Santhimandiram Ayurvedic Hospital — Website

Static HTML/CSS website for Santhimandiram Ayurvedic Hospital.

---

## Stack

- Pure HTML + CSS + vanilla JS — no framework
- Deployed on **Cloudflare Pages** via Wrangler CLI (auto-deploys on file save via Claude Code hook)
- Form submissions via **FormSubmit.co** (no account needed, unlimited free tier)
- Preview server: Python `http.server` on port 8847

---

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `about.html` | About Us |
| `treatments.html` | Treatments |
| `packages.html` | Packages |
| `gallery.html` | Gallery |

Shared styles in `styles.css`. Each page also has an inline `<style>` block for page-specific and mobile overrides.

---

## Forms

All 5 pages have a unified enquiry modal form.

**Current test recipient:** `dwish543@gmail.com`
**Final recipient (swap when ready):** `ayurvedahospitalsanthimandiram@gmail.com`

To swap: find `dwish543@gmail.com` in all 5 HTML files and replace with the hospital email. FormSubmit will send an activation email to the new address — click it to enable delivery.

FormSubmit hidden fields used:
- `_subject` — email subject line
- `_template=table` — clean table layout in emails
- `_captcha=false` — disabled (not needed for low-traffic site)
- `_honey` — honeypot spam trap (hidden field, bots fill it, humans don't)

---

## Design Tokens (CSS variables)

```css
--dark-green: #1c3328
--mid-green:  #4a7a3d
--light-green: #e4ede0
--white:      #ffffff
--border:     (light border color)
--font-serif: 'Cormorant Garamond'
--r-pill:     100px
--r-xl:       40px
```

---

## Mobile Breakpoints

- `max-width: 768px` — tablet/mobile
- `max-width: 480px` — small phone

---

## Key Design Decisions

**Credibility bar — 4 items, not 5**
Originally 5 credentials. "Govt. Approved" and "Green Leaf Certified" were combined into one ("Certified / Govt. & Green Leaf") to allow a clean 2×2 grid on mobile instead of an awkward 5-item layout.

**Navbar border-radius on mobile: 28px (not pill)**
The navbar uses `--r-pill` (100px) on desktop. On mobile this was changed to `28px` so the dropdown opens as a clean rectangle rather than a tall capsule shape.

**Testimonials — horizontal scroll on mobile**
Cards use `scroll-snap-type: x mandatory` with `::before`/`::after` pseudo-elements as edge spacers (`flex: 0 0 8%`) to keep each card centered symmetrically when snapped.

**Stats bar on About page — horizontal scroll on mobile**
Same scroll-strip pattern, `min-width: 104px` per stat so they don't collapse.

---

## Pending / Still Needed

- [ ] **Real photos** — all image blocks are placeholder divs (`[ PHOTO ]`, `[ CAMPUS PHOTO ]`, doctor cards, gallery, video block). Awaiting assets from hospital.
- [ ] **Doctor names + bios** — placeholder text throughout
- [ ] **Social links** — Instagram, Facebook, WhatsApp, YouTube icons in footer all point to `#`
- [ ] **Swap form email** — change `dwish543@gmail.com` → `ayurvedahospitalsanthimandiram@gmail.com` across all 5 pages, then click activation email
- [ ] **Any additional content** — treatments list details, package pricing, about page copy

---

## Local Development

```powershell
python -m http.server 8847 --directory C:\Users\dwish\Downloads\santhimandiram_website\santhimandiram
```

Then open `http://localhost:8847` in browser.

---

## Deployment

Cloudflare Pages auto-deploys via Wrangler on save (configured in Claude Code hooks). Manual deploy:

```powershell
wrangler pages deploy . --project-name=santhimandiram
```
