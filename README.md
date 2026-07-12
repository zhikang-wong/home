# Personal Website — Zhi Kang Wong

A personal, story-driven single page — *not* a résumé. Plain HTML + CSS, **no build step** — what you see is what ships. The organizing idea: the music ↔ product duality ("product leader by day, bass player by night, and I'm increasingly convinced they're the same job").

## Files
```
index.html        # all the content + structure, one page with anchor-nav sections
style.css         # all the styling — "Editorial Operator" theme (edit :root variables to re-theme)
assets/img/       # profile photo, signature, and company/school logos go here (see that folder's README)
CNAME             # custom domain (added when you map hello-zhikang.com)
```

## Page structure
Hero (the duality hook) → About → Why I do what I do → Beliefs → Music → Fitness → Building → Work chronology + Education → Get in Touch. Sticky translucent nav with in-page anchor links.

## Design
- **Type:** Fraunces (display serif) + Inter (body), loaded from Google Fonts.
- **Palette:** warm cream background, single clay accent (`--accent: #c0562f`). All tokens live in `style.css` `:root`; dark mode is automatic via `prefers-color-scheme`.
- **Motion:** scroll-reveal on sections, guarded by `prefers-reduced-motion` and a `.js` class gate (no JS = everything visible).

## Edit it
Open `index.html` and edit the text directly — each section is clearly commented. Golden rule: edit only text between `>` and `<`; don't touch tags, classes, or `href` values. To re-theme, change the colour variables at the top of `style.css`.

## Preview locally
Just open `index.html` in a browser. Or serve it:
```bash
cd "Personal Website"
/usr/bin/python3 -m http.server 8000   # then visit http://localhost:8000
```
(Use the full `/usr/bin/python3` path — the `/usr/local/bin/python3` install on this Mac is broken and gets killed by macOS on launch.)

## Add your images
The site works without them (ZK-initials avatar fallback; missing logos/signature hide themselves):
- `assets/img/profile.jpg` — headshot
- `assets/img/signature.png` — signature (ideally transparent PNG)
- `assets/img/grab.png`, `stellar.png`, `saf.png` — work logos
- `assets/img/quantic.png`, `nus.png`, `stanford.png` — education logos

## Deploy (GitHub Pages)
1. Push this repo to GitHub.
2. Repo → **Settings → Pages** → Source: **Deploy from a branch** → `main` / `root`.
3. Live at `https://zhikang-wong.github.io/personal-website/` within a minute.
4. **Custom domain (optional):** add a `CNAME` file containing `hello-zhikang.com`, set it in Settings → Pages, then point your domain's DNS (a CNAME record to `zhikang-wong.github.io`).
