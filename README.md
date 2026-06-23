# Personal Website — Zhi Kang Wong

A simple, fast, dependency-free personal site. Plain HTML + CSS, **no build step** — what you see is what ships. Replicated from the original Notion page so it's easier to maintain and version-control.

## Files
```
index.html        # all the content + structure
style.css         # all the styling (edit the :root variables to re-theme)
assets/img/       # profile.jpg and signature.png go here (see that folder's README)
CNAME             # custom domain (added when you map hello-zhikang.com)
```

## Edit it
Open `index.html` and edit the text directly — each section is clearly commented (Hero, Mission, Beginnings, Journey, Education, Get in Touch). To re-theme, change the colour variables at the top of `style.css`. Light/dark mode is automatic (follows the visitor's system setting).

## Preview locally
Just open `index.html` in a browser. Or serve it:
```bash
cd "Personal Website"
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Add your images
The site works without them (it shows a "ZK" initials avatar as a fallback), but to match the original:
- Save your headshot as `assets/img/profile.jpg`
- Save your signature (ideally transparent PNG) as `assets/img/signature.png`

## Deploy (GitHub Pages)
1. Push this repo to GitHub.
2. Repo → **Settings → Pages** → Source: **Deploy from a branch** → `main` / `root`.
3. Live at `https://zhikang-wong.github.io/personal-website/` within a minute.
4. **Custom domain (optional):** add a `CNAME` file containing `hello-zhikang.com`, set it in Settings → Pages, then point your domain's DNS (a CNAME record to `zhikang-wong.github.io`).
