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
1. Create a repo named `<your-username>.github.io` (gives you `https://<your-username>.github.io`).
2. Push these files to the `main` branch.
3. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Optional custom domain: add it under Settings → Pages and create a `CNAME` DNS record pointing to `<your-username>.github.io`.
