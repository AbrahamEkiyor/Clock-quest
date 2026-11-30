# Clock Quest

A static web game that teaches children to read analog clocks: 13 short lessons and 10 quiz levels.
No build step and no dependencies. Progress is saved in the browser (localStorage).

## Files
- `index.html`: the whole game (HTML, CSS and JavaScript)
- `manifest.webmanifest`, `icons/`, `favicon.svg`: home screen install support
- `sw.js`: service worker, so the game opens offline after the first visit
- `vercel.json`: security headers and caching rules

## Deploy on Vercel

### Option A: from GitHub (recommended)
1. Create a new GitHub repository and push this folder to it.
2. Go to https://vercel.com/new and import the repository.
3. Set **Framework Preset** to **Other**. Leave Build Command, Output Directory and Install Command empty.
4. Click **Deploy**. Every future push to the main branch redeploys automatically.

### Option B: Vercel CLI
```
npm i -g vercel
cd clock-quest
vercel          # first deploy (preview)
vercel --prod   # production deploy
```

## Test locally
```
python3 -m http.server 3000
```
Then open http://localhost:3000. (Service workers work on localhost.)

## Notes
- If you add new files that should work offline, add them to the `FILES` list in `sw.js`.
- The font (Fredoka) loads from Google Fonts; if it is unavailable the game falls back to a system font.
- Add a custom domain under Project Settings > Domains in Vercel.
