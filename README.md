# B2B Industrial Trading — Overview Catalogue Page

A clean, single-page overview of the six product verticals B2B Industrial
Trading (Bengaluru) supplies to manufacturers across the city.

No build step, no dependencies — just HTML + CSS + a tiny bit of inline JS.

## Files

```
index.html            ← the entire page (edit this to update content)
assets/css/styles.css ← design system (colors, typography, layout)
README.md             ← this file
```

## Categories on the page

1. MRO Supplies
2. Cutting Tools
3. Plastic Raw Materials
4. Safety & PPE
5. Lubricants & Cleaning Chemicals
6. Packaging Raw Materials & Supplies

Each section is a short overview — a title and a one-paragraph blurb.
There's also a short "why buy from us" strip and a contact block with
an enquiry form.

## How to edit

Everything lives directly in `index.html` — open it in any editor and
edit the text in place. A few tips:

- **Category title & blurb** — inside each
  `<article class="cat-card" id="...">` block. Just edit the `<h3>` and
  the `<p>` that follows it.
- **Add a new category** — copy one of the 6 `<article class="cat-card">`
  blocks, change the `id`, the icon SVG, the number (e.g. `07 ·`), and
  add a matching link in the `<div class="anchor-nav">` strip at the top.
- **Contact details** — phone, email, and address are in the
  `<aside class="contact-info">` block and the footer. Search for
  `+91 00000 00000` and `sales@b2bindustrial.example` to replace.
- **Colors / fonts** — change the CSS variables in the `:root` block at
  the top of `assets/css/styles.css` (`--accent` is the orange, `--navy-900`
  is the primary dark).
- **Hero tagline** — inside `<section class="hero">` in `index.html`.

The contact form currently shows a confirmation toast locally. To wire it
up to your email/CRM, swap the `submitEnquiry` function at the bottom of
`index.html` with a `fetch(...)` call to whatever endpoint you use
(Formspree, Google Forms, a WhatsApp deep-link, etc.).

## Run locally

Either just double-click `index.html` to open it in a browser, or serve
the folder so smooth-scroll anchors behave nicely:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploy (Netlify)

The enquiry form is wired to **Netlify Forms** — when deployed, submissions
land in the Netlify dashboard and in your email inbox.

### Option A — Manual drag-and-drop (fastest first deploy)

1. Sign up / log in at [netlify.com](https://www.netlify.com).
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
3. Drag the entire project folder onto the drop zone. You get a live URL
   like `your-site-name.netlify.app` within seconds.
4. **Site configuration → Change site name** → pick a friendly subdomain.
5. **Forms → contact → Settings & usage → Form notifications → Add
   notification → Email notification** — enter the email address you want
   enquiries delivered to.

### Option B — Continuous deployment from this git repo

Once this folder is pushed to GitHub / GitLab / Bitbucket:

1. Netlify dashboard → **Add new site → Import an existing project**.
2. Pick your provider, authorise, select the repository.
3. Keep the defaults (build command: blank, publish directory: `.`). The
   included `netlify.toml` already sets this.
4. Click **Deploy site**. Every subsequent `git push` to the main branch
   auto-deploys within a minute.
5. Enable form notifications the same way as in Option A.

## Push to GitHub

This project has been initialised as a git repo with a first commit. To
publish it:

1. Create a new **empty** repository on GitHub (no README, no .gitignore,
   no license — the repo must be empty so the push doesn't conflict).
2. In a terminal, from this folder, run:

   ```bash
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git branch -M main
   git push -u origin main
   ```

3. Subsequent updates:

   ```bash
   git add .
   git commit -m "Describe what changed"
   git push
   ```

## Contact details in the code

Three places reference the real phone / email / WhatsApp. Search and
replace all of these if they ever change:

- Phone: `+917022492563` (in `tel:` and `wa.me/` links) and the
  formatted display `+91 70224 92563`.
- Email: `n020599d@gmail.com`.
- Business name: `B2B Industrial Trading` (header, footer, meta).
