# Walks Support

Static support page for the Walks iOS app, hosted on GitHub Pages.

## Publish steps (one-time, ~3 minutes)

1. Go to https://github.com/new
2. Repository name: `walks-support`
3. Visibility: **Public** (required for free GitHub Pages)
4. Do **not** initialize with README / gitignore / license
5. Click Create repository
6. Come back to this terminal and run the commands below.

## Push commands

```bash
cd /Users/gaspardm/Downloads/walks-support
git init -b main
git add index.html README.md
git commit -m "Initial Walks support page"
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/walks-support.git
git push -u origin main
```

Replace `<YOUR_GITHUB_USERNAME>` with your actual GitHub username.

## Enable GitHub Pages

1. Go to `https://github.com/<YOUR_GITHUB_USERNAME>/walks-support/settings/pages`
2. Under **Source**, select `Deploy from a branch`
3. Branch: `main` / folder: `/ (root)`
4. Save

The site will be live at:

```
https://<YOUR_GITHUB_USERNAME>.github.io/walks-support/
```

It takes 30-90 seconds after enabling. Once it loads, paste the URL back in the chat and the App Store Connect Support URL will be set.
