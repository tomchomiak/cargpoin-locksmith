# Cargopin Locksmith — website

A lightweight, static locksmith website (plain HTML + CSS, no build step). Deploys to Vercel as-is.

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Home — hero, services grid, smart-lock feature, process, areas, reviews, FAQ |
| `services.html` | Detailed breakdown of each service |
| `about.html` | Company story + values |
| `contact.html` | Contact details + quote request form |
| `styles.css` | Shared design system (edit `:root` tokens to re-skin) |
| `favicon.svg` | Site icon |
| `vercel.json` | Enables clean URLs (`/services` instead of `/services.html`) |

## Before you go live — customize these

The site is localized to **Manhattan, IL / Will County** with phone **(708) 719-0749**. Remaining things to check:

1. **Email** — `info@cargopin.net`. Point this mailbox at your inbox, or change it.
2. **Hero background image** — see "Hero van photo" below. **Required for the homepage background to show.**
3. **Reviews** — the three testimonials (Manhattan, Elwood, New Lenox) are illustrative. Replace with real ones, or remove the section, before representing them as genuine customer reviews.
4. **Stats** — "12+ years", "30 min", "4.9★" in the hero card. Set to whatever is true for you.
5. **Contact form** — see below.

## Hero van photo

The homepage hero (`index.html`) uses a photo as its background, dimmed by a dark navy overlay so the white text stays readable. It's wired to load from:

```
images/van.jpg
```

**Save your van photo there** (the folder already exists). Replace it with your own photo (keep the name `van.jpg`), or if you use a different name/format, update the `url("images/van.jpg")` line in `styles.css` (in the `.hero` block).

Tips:
- A wide landscape shot (roughly 2000×900 or wider) works best — it's cropped with `background-size: cover`.
- If the file is missing, the hero still renders as a clean navy gradient — nothing breaks.
- To shift how much of the van shows through, adjust the middle `linear-gradient(...)` opacities in the `.hero` rule (lower alpha = more visible van).

## Wiring up the contact form (optional, no backend needed)

The form in `contact.html` posts to [Formspree](https://formspree.io):

1. Sign up (free tier is fine) and create a form.
2. Copy your form ID and replace `YOUR_FORM_ID` in `contact.html`:
   `action="https://formspree.io/f/YOUR_FORM_ID"`

Until then the form renders but won't deliver messages. The phone and email links work regardless.

## Deploy to Vercel

**Option A — drag & drop (easiest)**
1. Go to https://vercel.com and log in.
2. New Project → import, or just drag this folder onto the dashboard.
3. Framework preset: **Other**. No build command, output directory is the root. Deploy.

**Option B — CLI**
```bash
npm i -g vercel
cd cargpoin-locksmith
vercel          # preview deploy
vercel --prod   # production deploy
```

**Point cargopin.net at it**
In the Vercel project → Settings → Domains → add `cargopin.net` and `www.cargopin.net`, then update the domain's DNS/nameservers as Vercel instructs.

## Preview locally

```bash
npx serve .
# or
python3 -m http.server 8000
```
Then open http://localhost:8000.
