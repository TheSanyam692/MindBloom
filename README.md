# MindBloom (Static SPA)

This folder contains a static single-page MindBloom app (`mindbloom-upgraded-spa.html`).

To deploy this site on GitHub Pages using the included GitHub Actions workflow:

1. Create a new GitHub repository and push this folder's contents to the `main` branch.

```bash
git init
git add .
git commit -m "Initial MindBloom site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```

2. The workflow `.github/workflows/pages.yml` will run on push to `main`. It copies the SPA into `public/index.html` and deploys the `public/` directory to GitHub Pages.

3. Wait a few minutes; your Pages site will be published at `https://<your-username>.github.io/<repo>/`.

Notes:
- The repo is published using the official `actions/deploy-pages`. No secrets are required.
- If you want a custom domain, add a `CNAME` file to the repository or set it in the Pages settings.

If you want, I can:
- Replace the existing root `index.html` with the SPA (so no redirect needed).
- Create a `CNAME` for a custom domain.
- Initialize a git repo here and push (I cannot push to your GitHub without credentials).
