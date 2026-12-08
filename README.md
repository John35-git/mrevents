# Sony Advertisers — Website

Static 3D website for **Sony Advertisers** (Offline Advertising, Printing & Branding Across India).

## Project Structure

- `index.html` — Self-contained 3D website (HTML, CSS, JS, and embedded assets)
- `vercel.json` — Vercel static hosting configuration and security/cache headers
- `robots.txt` — Search engine crawler configuration
- `.gitignore` — Git ignore rules for Vercel, OS, and editor files

## Local Preview

Run a local static server from the project root:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

## Push to GitHub & Deploy to Vercel

1. Initialize Git and commit (if not already initialized):

   ```bash
   git init -b main
   git add .
   git commit -m "Initial commit: prepare site for Vercel"
   ```

2. Add your GitHub repository remote and push:

   ```bash
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

3. Deploy on Vercel:
   - Go to [vercel.com/new](https://vercel.com/new), import your GitHub repository, and click **Deploy** (no build command or framework preset is needed; leave **Framework Preset** as `Other` and **Output Directory** empty / `.`).
   - Or deploy directly from the CLI with `npx vercel --prod`.
