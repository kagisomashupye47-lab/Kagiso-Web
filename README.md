# Kagiso Web

Marketing website for **Kagiso Web** — modern, responsive websites for growing businesses.

A plain static site (HTML, CSS and a little JavaScript). No build step or dependencies.

## Project structure

```
├── index.html          # the whole website
├── 404.html            # shown for unknown pages on GitHub Pages
├── favicon.ico
├── assets/             # logo and icons
├── .nojekyll           # tells GitHub Pages to serve files as-is
└── README.md
```

## Contact email

The contact/checkout form opens the visitor's email app addressed to the address set in `BUSINESS_EMAIL` near the bottom of `index.html` (currently `kagisowebsa@gmail.com`). Change it there if it ever needs to be different.

## Deploy with GitHub Pages

1. Create a new repository on GitHub (for example `kagiso-web`).
2. Upload all of these files to the repository root (or push with git, see below).
3. In the repository go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, then **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

### Using git

```bash
git init
git add .
git commit -m "Initial commit: Kagiso Web website"
git branch -M main
git remote add origin https://github.com/<your-username>/<repository-name>.git
git push -u origin main
```

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

then visit http://localhost:8000.
