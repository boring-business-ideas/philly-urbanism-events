# Philadelphia Urbanism Events

A daily Vercel cron job pulls events from Philadelphia urbanist groups' and agencies' websites into four public Google Calendars. The site at phillyurbanismevents.com offers subscribe links and custom `/feed.ics` feeds.

This file also guides the submission agent that CI runs.

## Where to read first

- Before adding, fixing, moving or removing a source, read the README's "Add a source" and "Known fragile spots" sections, and copy the adapter in `src/sources/` closest to the site's format.
- For running the sync or the site locally, and troubleshooting, read `docs/running-locally.md`.

## Commands

- `npm run dry-run` fetches every source and prints what it found, without touching Google. It's the check for any source change.
- After changing a file in `src/` or `api/`, restart `npm run dev`. It doesn't reload them; `public/` and `templates/` take effect on a browser reload.
- `.npmrc` sets `legacy-peer-deps=false` so `package-lock.json` includes peer dependencies, which CI's `npm ci` needs. Install with the repo's `.npmrc` in effect and commit the lockfile it produces.

## Conventions

- Order in `src/sources/index.ts` decides which copy of a duplicate event is kept. Put organizers before sites that repost other groups' events.
- `src/render.ts` builds the same home-page HTML as `public/app.js` does in the browser. Change both together.
- When the number of sources changes, update the source tables and counts in `README.md`, the "15 … groups" counts in `templates/index.html` and `assets/og-image.html`, and run `npm run og-image` (needs Google Chrome) to redraw `public/og-image.png`.
- The repo is public. Keep email addresses (for example, from "Submit a calendar" responses) out of code, commits, issues and pull requests.

## Before you commit

- `npm run typecheck` passes.
- For a source change, `npm run dry-run` shows the source fetching without errors, with sensible titles, Philadelphia times, locations and links.

Once these pass, push straight to `main`; it deploys to production on Vercel.

## Ask first

- `npm run sync`: it writes to the live public calendars people subscribe to. Run `npm run dry-run` first.
- Changing `.github/workflows/`, `automation/`, `vercel.json` (the cron schedule), or anything to do with keys and secrets.
