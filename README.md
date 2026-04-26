Texture's Home Decor & Furnishing — Static site scaffold

Business details

- Business Name: Texture’s Home Decor & Furnishing
- Specializations: Curtains, Blinds, Wallpaper, Flooring
- Contact Number: +91 9439943871
- Address: #71/1, 1st Floor, Near Prestige City, Chambenahalli, Sarjapura Road, Bangalore - 562125

What I created

- `index.html` — Home screen (hero, arrivals, categories)
- `product.html` — Product page (detail view)
- `visualizer.html` — Room visualizer UI
- `category.html` — Category grid
- `.github/workflows/pages.yml` — GitHub Actions workflow to publish to GitHub Pages

Local test

Start a simple HTTP server and open http://localhost:8000

```bash
python3 -m http.server 8000
# or (if you have Node installed)
npx serve .
```

Publish on GitHub (quick steps)

1. Create a new repository on GitHub (or use an existing one).
2. From this folder, run (or let me run these commands):

```bash
# initialize, add and commit files
git init
git add .
git commit -m "first commit"
git branch -M main
# set your remote (example below uses SSH)
git remote add origin git@github.com:dukevikkivlogs1999-code/Furnishing.git
git push -u origin main
```

GitHub Pages

The repository contains a GitHub Actions workflow that will publish the site to GitHub Pages when you push to `main`. After the first push, check the repository's Actions tab and the Pages settings to confirm the site URL.

If the `git push` fails due to authentication (SSH key missing or not configured), push from your machine or configure deploy keys/SSH access on the runner.

Next steps I can help with

- Commit & push the repo for you (you provided the remote URL; I'll attempt the push now)
- Add a custom domain (CNAME)
- Convert to a framework (React/Vite) or add SSG pipeline
- Polish styling, accessibility, or add interactive JS

If you'd like me to push now, I'll attempt to initialize git and push to the remote you specified.