# Academic website

Plain HTML + CSS, no build step. Edit the `.html` files directly.

## Files
- `index.html` — About: bio, research interests, news
- `publications.html` — papers (copy an `<li>` block to add one)
- `teaching.html` — courses and syllabi
- `cv.html` — appointments, education, projects, grants, talks
- `style.css` — all styling; change `--accent` at the top to recolor the site
- `assets/` — put `portrait.jpg`, `cv.pdf`, `papers/*.pdf`, `teaching/*.pdf` here

The name, nav and footer are repeated at the top/bottom of each page — update all four.

## Preview locally
    python3 -m http.server 8000     # then open http://localhost:8000

## Publish on GitHub Pages
Live at https://www.jeffreymatthewcarroll.com (also jmcarroll422.github.io; repo: github.com/jmcarroll422/jmcarroll422.github.io). After editing pages, run `git add -A && git commit -m "Update" && git push`.

Setup steps used:
1. Create a repo named `<your-username>.github.io`.
2. Push these files to the `main` branch.
3. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Custom domain: set in Settings → Pages (CNAME file). DNS is managed in Weebly/Square: four A records for @ (185.199.108-111.153) and a CNAME www → jmcarroll422.github.io. Keep the Google TXT and MX records.

## Automatic CV updates
Whenever `~/Desktop/CV/CV - Carroll, Jeffrey.pdf` changes, the site's `assets/cv.pdf` is replaced and pushed to GitHub (live about a minute later).

- Script: `~/.local/bin/academic-website-sync-cv.sh`
- Runs via the helper app `~/Applications/CV Sync.app` (it holds the macOS permission to read the Desktop)
- Triggered by: `~/Library/LaunchAgents/com.jmcarroll422.academic-website-cv-sync.plist` (also runs at login)
- Log: `~/Library/Logs/academic-website-cv-sync.log`

Only the PDF syncs; edit the HTML pages yourself when you add papers, talks, or courses.

To turn it off:

    launchctl bootout gui/$(id -u)/com.jmcarroll422.academic-website-cv-sync
