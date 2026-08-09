# K. Rishitha — Portfolio Site

A single-page, fully responsive portfolio built from your resume. Static HTML/CSS/JS — no build step, no dependencies to install.

## File Structure

```
portfolio/
├── index.html                        # entire site (HTML + CSS + JS in one file)
├── assets/
│   └── Rishitha_Kalava_Resume.pdf    # powers the "View Resume" download button
└── README.md
```

## Design Notes

- **Palette**: warm paper background, deep ink text, forest-teal + amber "signal" accent — evokes an engineer's lab notebook, not a generic AI gradient theme.
- **Type**: Fraunces (display/serif) for headlines, Inter (body), JetBrains Mono for labels/code — mirrors how you already frame your work as an "engineering notebook."
- **Signature element**: the terminal-style `profile.json` panel in the hero and the command-line headers on each project card (`$ run jarvis_smart_mirror.py`), plus a live "signal trace" scroll-progress bar at the top of the page.
- **Dark/light toggle**: top-right, persists via `localStorage`, respects system preference on first visit.
- **Motion**: scroll-reveal on every section, animated skill bars, respects `prefers-reduced-motion`.

## Setup Instructions (run locally)

No build tools needed — it's plain HTML/CSS/JS.

1. Keep `index.html` and the `assets/` folder together in the same directory.
2. Open `index.html` directly in a browser, **or** serve it locally:
   ```bash
   # Python
   python -m http.server 8000
   # then visit http://localhost:8000
   ```

### To personalize further
- Swap `assets/Rishitha_Kalava_Resume.pdf` with an updated resume any time (keep the same filename, or update the `href` in the "View Resume" button in `index.html`).
- Update email/phone/links by editing the `#contact` section — a single source of truth, so change it once.
- The contact form currently opens the visitor's email client via `mailto:` (no backend). To capture messages instead, wire the form's `submit` handler to a service like Formspree, EmailJS, or your own API endpoint.

## Deployment

### Option A — GitHub Pages (free, easiest)
1. Create a new GitHub repo (e.g. `portfolio`).
2. Push these files to the repo root:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/RishithaKalava/portfolio.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Source → Deploy from branch → main / (root)**.
4. Your site goes live at `https://rishithakalava.github.io/portfolio/`.

### Option B — Netlify
1. Go to [netlify.com](https://netlify.com) → **Add new site → Deploy manually**.
2. Drag the whole `portfolio` folder into the upload area.
3. Netlify assigns a live URL instantly; add a custom domain later under **Domain settings** if you want one.

### Option C — Vercel
1. Go to [vercel.com](https://vercel.com) → **Add New Project**.
2. Import the GitHub repo (or drag-and-drop the folder via the CLI: `vercel deploy`).
3. Framework preset: **Other** (static site) — no build command needed.

## Future Enhancements

- Add real project screenshots/GIFs to the project cards.
- Wire the contact form to Formspree/EmailJS for direct message capture.
- Add a blog/notes section linked to your AI/ML engineering notebook chapters.
- Add subtle parallax or a live GitHub-contributions widget near the hero.
- Add structured data (`schema.org/Person`) in a `<script type="application/ld+json">` block for richer search results.
- Swap the inline SVG favicon for a designed one once you have a personal mark/logo.
