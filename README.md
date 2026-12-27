# Pure Prep site

Static landing page and waitlist for [Pure Prep](https://pureprep.app), served by GitHub Pages from `main` (root) with the custom domain in `CNAME`.

Pure Prep was built with AI-assisted development. I (Claire / leyuh) designed, directed, and shipped the product. The iOS app is live on the App Store, and the site is at [https://pureprep.app](https://pureprep.app).

The root (https://pureprep.app/) is the landing page: Pure Prep is completely free on the web (https://app.pureprep.app) and on iPhone (App Store), with Google Play coming soon and Instagram / TikTok links. The waitlist is served at https://pureprep.app/waitlist/ (everything lives in `waitlist/`).

- `waitlist/index.html`: landing page and sign-up form (posts to the Pure Prep Waitlist Google Form in the background)
- `waitlist/privacy.html`: waitlist privacy policy
- `support/index.html`: public App Store support page at https://pureprep.app/support
- `app-privacy/index.html`: public Pure Prep app privacy policy at https://pureprep.app/app-privacy (the waitlist policy stays at /waitlist/privacy.html)
- `index.html`: landing page at `/` (uses `waitlist/styles.css` plus `assets/landing.css`)
- `assets/`: landing page styles and the app icon resized for the web (`app-icon-128/180/256/512.png`)
- `privacy.html`: redirects the old `/privacy.html` to `/waitlist/privacy.html`
- `404.html`: redirects unknown paths to `/`
- `waitlist/styles.css`: shared styles (app palette; the macro pie colors #4f7a48 / #b86b4b / #9a7a2e as accents; hand-coded SVG leaves in the background)
- `waitlist/assets/`: the Pure Prep app logo (`logo.png`, the Leaf P from leyuh/pure-prep `assets/logo.png`) and favicons / apple-touch / 192 / 512 icons generated from it; `waitlist/favicon.ico` (a copy stays at the root for browsers that request `/favicon.ico`)
- Hero card "An example day": 3 meals, about 2,110 kcal, portions and nutrition from the Pure Prep app's food database (`onboarding.js` FOOD)

No build step. Serve the repo root with any static server and open `/` or `/waitlist/`.
