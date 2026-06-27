# Ruolei Zeng Personal Homepage

This is a simple static personal academic homepage for GitHub Pages.

## Files

- `index.html` — main website content
- `styles.css` — page styling
- `.nojekyll` — tells GitHub Pages to serve the site as plain static files

## Edit before publishing

Open `index.html` and check these links:

```html
https://scholar.google.com/citations?hl=en&user=zO5fVsgAAAAJ
https://www.linkedin.com/in/ruolei-zeng-459a1216a
https://openreview.net/profile?id=~Ruolei_Zeng1
https://github.com/zeng0208
```

If your GitHub username is not `zeng0208`, replace the GitHub link and deployment URL accordingly.

## Optional CV button

To add your CV:

1. Put your PDF in this folder.
2. Rename it to `Ruolei_Zeng_CV.pdf`.
3. In `index.html`, find this line:

```html
<!-- <a class="button" href="Ruolei_Zeng_CV.pdf" target="_blank" rel="noopener">CV</a> -->
```

Remove the `<!--` and `-->`.

## Publish on GitHub Pages

### Browser method

1. Log in to GitHub.
2. Click **New repository**.
3. Name the repository exactly:

```text
zeng0208.github.io
```

If your GitHub username is different, use:

```text
YOUR_USERNAME.github.io
```

4. Make it **Public**.
5. Click **Create repository**.
6. Click **Add file → Upload files**.
7. Upload the files inside this folder, not the folder itself:
   - `index.html`
   - `styles.css`
   - `.nojekyll`
   - optional CV PDF
8. Click **Commit changes**.
9. Go to **Settings → Pages**.
10. Under **Build and deployment**, choose:
    - Source: **Deploy from a branch**
    - Branch: **main**
    - Folder: **/root**
11. Click **Save**.
12. Wait a few minutes, then visit:

```text
https://zeng0208.github.io
```

### Command-line method

```bash
git clone https://github.com/zeng0208/zeng0208.github.io.git
cd zeng0208.github.io

# copy index.html, styles.css, and .nojekyll into this folder

git add .
git commit -m "Create personal homepage"
git push origin main
```

Then enable GitHub Pages from **Settings → Pages** if it is not already enabled.
