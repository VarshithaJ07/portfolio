# Varshitha J — Portfolio

A React portfolio built with Vite. Project images, profile photos, certificates, and the resume are bundled with the site.

## Run locally

```sh
npm ci
npm run dev
```

## Verify a production build

```sh
npm run lint
npm run build
npm run preview
```

## Deploy to GitHub Pages

The site is configured for the repository path `/portfolio/`. Every push to `main` runs the workflow in `.github/workflows/deploy.yml`, which installs the locked dependencies, runs ESLint, builds the site, and deploys `dist` to GitHub Pages.

The workflow attempts to enable GitHub Pages automatically. If GitHub requires a repository owner to enable it, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source. The published site will be available at:

https://varshithaj07.github.io/portfolio/
