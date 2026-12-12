# Snapshot Studio

Standalone Astro site that captures public webpages at desktop and mobile sizes. Sample images work without Cloudflare credentials.

## Cloudflare Pages

Use `npm run build` and set the build output directory to `dist`. Keep the repository root as the Pages root so the `functions` directory is deployed alongside the Astro output.

In the Snapshot Pages project's **Settings → Variables and Secrets**, configure these for **Production** (and **Preview** if needed):

| Name | Value |
| --- | --- |
| `CF_ACCOUNT_ID` | Cloudflare account ID |
| `CF_BROWSER_RUN_TOKEN` | A Cloudflare API token scoped to that account with **Browser Run – Edit** permission. Add it as a secret. |

Redeploy after saving the settings. Open the site and try `https://example.com`. A successful request displays two downloadable PNGs. On plans with a low Quick Actions rate limit, the mobile image may take a few extra seconds.

The browser posts to `/api/screenshot`. The Pages Function calls Cloudflare Browser Run from the server and passes back the PNG. Keep the API token out of Git and client-side configuration.

## Local development

Run `npm ci` and `npm run dev` for the Astro UI. Live capture requires the Pages Functions runtime and the two settings above.
