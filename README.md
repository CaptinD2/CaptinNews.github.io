# Flight Log

A static blog site — no build step, no framework, just HTML/CSS you can open straight in a browser.

## Files
- `index.html` — homepage / post list
- `about.html` — about page
- `posts/` — one HTML file per blog post
- `styles.css` — all the styling

## Adding a new post
1. Copy `posts/iridium-acquisition.html` to `posts/your-new-post.html`.
2. Edit the title, designator (bump the LOG number), date, and body text.
3. Add a new `<article class="log-entry">` block to `index.html` linking to it (copy an existing one as a template).

## Publishing with GitHub Pages
1. Go to github.com and create a **new public repository** — call it whatever you want, e.g. `flight-log`.
2. On your computer, unzip this folder, then in a terminal inside it run:
   ```
   git init
   git add .
   git commit -m "first launch"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/flight-log.git
   git push -u origin main
   ```
   (Replace `YOUR-USERNAME` with your GitHub username.)
3. On GitHub, open the repo → **Settings** → **Pages** (left sidebar).
4. Under "Build and deployment", set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
5. Wait ~1 minute, refresh that page — GitHub gives you a live URL like `https://YOUR-USERNAME.github.io/flight-log/`.

That URL is public and free, and updates automatically every time you `git push` a change.
