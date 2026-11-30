# daycleus.com

The Daycleus website: one static page, no build step, no JavaScript. The app itself is at
https://app.daycleus.com (repository `daycleus`).

- `index.html` holds the page and its styles.
- `img/` holds screenshots of the app's demo account (WebP), `fonts/` the Geist font (SIL Open Font License).
- Deployed by Vercel (project `daycleus-site`) on every push to `main`.

To preview locally: `npx serve .` and open http://localhost:3000.
