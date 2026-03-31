# Deployment Guide - Sanity Studio

## GitHub Pages Deployment

**Live URL:** https://tomomh.github.io/sanity

### Prerequisites

1. **Create GitHub Repository**
   ```bash
   git init
   git remote add origin https://github.com/tomomh/sanity.git
   ```

2. **Add GitHub Secret**
   - Go to Repository Settings > Secrets and variables > Actions
   - Add secret: `SANITY_PROJECT_ID` = `hwdzm0je`

3. **Enable GitHub Pages**
   - Go to Repository Settings > Pages
   - Source: Select "GitHub Actions"

4. **Add CORS Origin in Sanity**
   - Go to https://www.sanity.io/manage/project/hwdzm0je/api
   - Click "Add CORS origin"
   - Add: `https://tomomh.github.io`
   - Check "Allow credentials"

### Deploy

```bash
# Push to main branch
git add .
git commit -m "Deploy Sanity Studio"
git push -u origin main
```

GitHub Actions will automatically build and deploy.

### Local Development

```bash
npm install
npm run dev
```

### Manual Build

```bash
npm run build
# Output in ./dist folder
```

---

## Alternative: Sanity Hosting

Sanity offers free hosting for studios:

```bash
# Deploy to Sanity hosting
npm run deploy
```

This deploys to: `https://your-project.sanity.studio`
