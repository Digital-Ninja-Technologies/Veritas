# Veritas website (v2)

New marketing / app-download site. Vite + vanilla JS, GSAP (ScrollTrigger) and Lenis.
Deployed as its own Vercel project (`veritas-web`, root directory `website`), separate from the existing waitlist site at the repo root.

```bash
npm install
npm run dev      # local dev
npm run build    # outputs dist/
```

## Before launch
- Set the real store links in `src/config.js` (`STORE_URLS.ios` / `.android`). While empty, the store buttons show "Store link not set yet".
- Swap the plain store buttons for the official App Store / Google Play badges.
- Remove `noindex` (meta tag in each HTML file and the `X-Robots-Tag` header in `vercel.json`).
- The contact form posts to the existing Formspree endpoint (`CONTACT_ENDPOINT` in `src/main.js`).
- `privacy.html` / `terms.html` are drafts written for the app (accounts, escrow, stablecoin funding, local payouts). Have counsel review them and confirm: the data/partners listed, the dispute process, fees/liability cap, the governing-law clause (Terms §13, which points to where Useveritas Limited is incorporated), and the contact emails.
- Footer "Ask AI about Veritas" links (ChatGPT / Claude / Perplexity) are generated in `vite.config.js` from `SITE_DOMAIN` + `ASK_PROMPT`. They only work once the site is publicly readable at that domain (remove the `noindex` meta/header, and make sure the domain is live). Gemini cannot be prefilled from a link, so its button opens Gemini and copies the question to the clipboard. The Grok link uses `grok.com/?q=`, which is not officially documented, so click it once after launch to confirm it still prefills.
- People photos in `public/img/people/` are **AI-generated and illustrative**, not real customers, creators or staff. Keep them unlabelled by name or role claims (no testimonials). Swap in real, consented photos by replacing the files with the same filenames and aspect ratios (`hero-woman` 4:5, `hero-man`/`vp-*`/`av-*` square, `freelancer`/`client`/`about-writer` 4:5, `about-duo` 3:2). Consider disclosing AI-generated imagery if your policies or local rules require it.
- Home hero background is a looping photo "film" (4 scenes in `public/img/hero/`, washed in brand yellow). To use a real video instead, add a muted loop at `public/video/hero.mp4` (and optionally `hero.webm`, tried first): 1280x720 or 1920x1080, ~6-12 s, no audio, ideally under 3 MB, with the key subject on the right half (the headline sits on the left). It takes over automatically and the photo loop hides; it's skipped on reduced-motion and data-saver.
- Calculator rates in `src/main.js` are illustrative only.
- `veripals.html` (creator program) is a draft: confirm the reward/payout terms, eligibility and content rules before launch. Applications post to the Formspree endpoint with subject "Veripals application".
- `about.html` is a draft built only from product facts. Add real company details when ready (founding story, founder note, team, milestones) and confirm the five values.
