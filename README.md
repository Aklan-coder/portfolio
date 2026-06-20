# Your Portfolio

A single-file, dependency-free personal portfolio. Edit it in VS Code, preview it
in a browser, and host it free on GitHub Pages.

## What's inside
```
portfolio/
├── index.html        ← the whole site (HTML + CSS + JS in one file)
├── README.md         ← this file
└── assets/
    ├── profile.svg   ← placeholder photo (replace with your profile.jpg)
    └── cv.pdf        ← placeholder CV (replace with your real PDF)
```

## 1. Edit your content
Open `index.html` in VS Code. Everything you need to change is clearly marked:

- **Top of the file** (the `<head>` and hero): your name, tagline, page title.
- **Bottom of the file**, inside `<script>` — labelled `EDIT YOUR CONTENT HERE`:
  - `LINKS`    → your GitHub, Google Scholar, LinkedIn, Substack, TikTok URLs
  - `FOCUS`    → the three "what I do" cards
  - `SKILLS`   → your tools (name + one-line description)
  - `RESEARCH` → your publications (title, venue, year, link)
  - `PROJECTS` → your projects. Each can have a `thumb` image, a `video`, and a
                 `gallery` of images — these show in the pop-up when a project is clicked.
  - `WRITING`  → your Substack posts
- Search the file for `[YOUR NAME]`, `[Your Name]`, `[you@email.com]`, `[City, Country]`
  and replace them.

### Add your photo, CV, and project media
Drop files into `assets/` and point to them:
- Photo: add `assets/profile.jpg`, then change `src="assets/profile.svg"` to `src="assets/profile.jpg"`.
- CV: replace `assets/cv.pdf` with your own (keep the same name and the button just works).
- Project video: add e.g. `assets/demo1.mp4`, then set `video:"assets/demo1.mp4"` on that project.
- Project images: add e.g. `assets/p1-a.png` and set `gallery:["assets/p1-a.png", ...]`.

## 2. Preview locally (VS Code)
- Easiest: double-click `index.html` → opens in your browser.
- Better (auto-reload): install the **Live Server** extension, then right-click
  `index.html` → "Open with Live Server".

## 3. Publish free on GitHub Pages
1. Create a new GitHub repo (e.g. `portfolio`).
2. Put these files in it (drag-drop on github.com works, or use git).
3. Repo → **Settings → Pages** → Source: `Deploy from a branch` → branch `main`, folder `/root` → Save.
4. Wait ~1 minute. Your site is live at `https://YOURUSERNAME.github.io/portfolio/`.

To get a clean `https://YOURUSERNAME.github.io` URL with no `/portfolio`, name the repo
exactly `YOURUSERNAME.github.io`.

That's it — no build step, no Node, no install.
