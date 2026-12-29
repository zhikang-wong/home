# Personal Website — Zhi Kang Wong

A single-page personal site, written like a short letter: a photo, a few paragraphs about who I am, what I do off the clock, my journey so far, and three icons for getting in touch. Plain HTML + CSS, **no build step**.

## Files
```
index.html        # all the content + structure
style.css         # all the styling (edit the :root variables to re-theme)
assets/img/       # photos and logos go here (see that folder's README)
CNAME             # custom domain: hello-zhikang.com
```

## Page structure
Cover band with the nav → About (portrait + letter) → optional photo → Off the clock (band + fitness) → Side projects (write-up plus a design-canvas of screenshots for each) → My journey (work, then education with school logos) → "Get in touch" with centred LinkedIn, GitHub and email icons.

## Design
- **Type:** Newsreader (serif, for the letter and headings) + Inter (for lists and labels), loaded from Google Fonts.
- **Palette:** warm white paper, deep teal accent, and a teal-to-rose cover gradient carried over from the old Notion page. All tokens live in `style.css` `:root`; dark mode follows the visitor's system setting.
- **Layout:** label on the left, content on the right; stacks to one column on phones.

## Edit it
Open `index.html` and edit the text directly. Each section is commented. Edit only the text between `>` and `<`; leave tags, classes and `href` values alone.

## Preview locally
```bash
/usr/bin/python3 -m http.server 8000
```
Then visit http://localhost:8000.

## Images
The page works without any of them. See `assets/img/README.md` for the filenames.

## Deploy (GitHub Pages)
1. Push this repo to GitHub.
2. Repo → **Settings → Pages** → Source: **Deploy from a branch** → `main` / `root`.
3. Live at `https://hello-zhikang.com/` within a minute (`https://zhikang-wong.github.io/home/` forwards there).
4. **Custom domain:** the `CNAME` file sets `hello-zhikang.com`. Its DNS is on Cloudflare: four A records for GitHub Pages (185.199.108.153 to 185.199.111.153) and `www` as a CNAME to `zhikang-wong.github.io`, all set to "DNS only".
