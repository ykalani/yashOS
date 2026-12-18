# yashOS

A macOS Finder–inspired desktop environment where every search generates a standalone interactive app on the fly using Groq's GPT-OSS 120B.

Live at [yash.kalani.name/yashOS](https://yash.kalani.name/yashOS/) (proxied from the independent Vercel project at [yashos-eosin.vercel.app](https://yashos-eosin.vercel.app)). Read the architecture write-up on [Postcardfolio's Tech Blog](https://yash.kalani.name/tech-blog#yashos).

## How it works

- [index.html](index.html), [app.js](app.js), [autocomplete.js](autocomplete.js), [styles.css](styles.css), and [motion.js](motion.js) / [motion.css](motion.css) render the Finder shell, Dock, search suggestions, and window transitions.
- Typing suggests matching app ideas and recent searches locally without calling the API. The typed query is always offered first.
- Selecting a suggestion or submitting Search posts the query and measured viewport size to [/api/forge](api/forge.js).
- [live.js](live.js) builds the system prompt, streams the response from Groq, and wraps the returned single-file HTML document with a restrictive Content Security Policy inside a sandboxed `iframe` (`allow-scripts`, no same-origin access, `connect-src 'none'`).
- A detected startup error triggers at most one repair attempt per submission. Manual **Fix** sends the current HTML source (not live input values), and **Undo fix** restores the prior frame. There is no idle auto-improve loop.

## Environment variables

Set `GROQ_API_KEY` server-side in your Vercel project (Production) or local environment. Never put it in static files.

The [server function](api/forge.js) enforces a per-IP in-memory limit per warm process; this is not a substitute for [Groq rate limits](https://console.groq.com/docs/rate-limits).

## Local development

```sh
npm test
npm run dev
```

Open `http://127.0.0.1:5173`. To run the browser check (mocked `/api/forge` by default, or pass `--live` against a configured key) in a second terminal with Playwright available:

```powershell
$env:SCENE_URL = 'http://127.0.0.1:5173'
npm run check:browser
```

Set `PLAYWRIGHT_MODULE` and `PLAYWRIGHT_CHROMIUM_EXECUTABLE` if Playwright or Chromium is installed externally.

## Deployment

Deployed independently on Vercel from this repository (`vercel.json` configures the `/api/forge` function timeout and static asset caching; `.vercelignore` excludes tests, scripts, and docs). `postcardfolio` proxies `/yashOS/` to this project so updates here go live at `yash.kalani.name/yashOS/` without redeploying the portfolio.
