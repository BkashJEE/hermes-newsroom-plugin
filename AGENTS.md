# Hermes Newsroom Desktop plugin

- This repo owns the Hermes Desktop wrapper, not the Newsroom web app. Start at `desktop/plugin.js` for sidebar, embedded URL, launcher, or theme issues.
- For Hermes gateway address, authentication, or connectivity from the web app, start at `src/newsroom/hermes/server.ts` in [hermes-newsroom](https://github.com/BkashJEE/hermes-newsroom).
- If the same URL works in a normal browser but fails inside Hermes Desktop, start here. If it fails in both, start in the web app.
- For plugin changes, run `npm test` and `npm run build` (syntax check).
