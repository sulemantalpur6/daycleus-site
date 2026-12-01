# daycleus.com

The Daycleus website: one static page, with no build step and no libraries. The app itself is at
https://app.daycleus.com (repository `daycleus`).

- `index.html` holds the page, its styles and one small script: the scroll scenes, slides, Scheduler buttons,
  header and menu. With reduced motion, in windows under 600px high or without JavaScript, the scenes are
  ordinary sections.
- The look comes from the app's design system (`DESIGN.md` in the `daycleus` repository).
- `img/` holds pictures of the app's design boards with demo content (WebP), and `share.jpg` for shared links.
  Browsers keep images for up to 7 days, so give a changed picture a new name.
- `fonts/` holds the Geist font (SIL Open Font License).
- Deployed by Vercel (project `daycleus-site`) on every push to `main`.

To preview locally: `npx serve .` and open http://localhost:3000.
