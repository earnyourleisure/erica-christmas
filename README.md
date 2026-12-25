# 🎄 Merry Christmas, Erica Luliana ❤️

A personal Christmas card page featuring our red Christmas tree and fireplace photo.

## Files

- `index.html` — the card page
- `images/tree.jpg` — our Christmas tree photo (web-optimised: 1000px wide, ~204 KB, location data removed)

## View locally

Open `index.html` in a browser, or run a local server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Put this on GitHub

### Option A — Add to an existing repository (easiest)

1. Open your repository on GitHub → **Add file → Upload files**
2. Upload `index.html` and the `images/tree.jpg` file (keep the `images` folder structure)
3. Commit the changes

### Option B — New repository + GitHub Pages (gets you a shareable link)

1. Create a new repository on GitHub (e.g. `merry-christmas-erica`)
2. Upload `index.html` + `images/tree.jpg` as above, or push with git:

```bash
git init
git add .
git commit -m "Merry Christmas card for Erica Luliana"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

3. In the repo: **Settings → Pages → Deploy from a branch → `main` / (root) → Save**
4. Your card will be live at: `https://YOUR-USERNAME.github.io/YOUR-REPO/`

> ⚠️ Note: if the repository is public (needed for free GitHub Pages), anyone with the link can see the photo. Use a private repo + manual upload if you'd rather keep it private, and send the files directly instead of a Pages link.

## Edit the message

Open `index.html` and look for the `<p class="message-text">` block to change the words, and the `<h1 class="her-name">` line for the name.
