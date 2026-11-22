# Publishing the Flow Stage on a subdomain

**Status (2026-11-22): live again at https://n8n.aiopsexpert.com.** The `n8n` DNS record had been removed on 2026-11-16 during the main-site fix. It was added back on 2026-11-22 as a single `ALIAS` record (`n8n` to `n8n.aiopsexpert.com.cdn.hstgr.net.`, TTL 300), the same pattern `audit.aiopsexpert.com` uses. Checked afterwards: the page loads over HTTPS (111,810 bytes, the same file), the main site and `www` still load from Vercel, and the `@` and `www` records were unchanged. No Hostinger CDN or hosting settings were touched.

**How the other names are set up**
| Name | Hosted where | DNS record |
|---|---|---|
| `aiopsexpert.com`, `www` | Vercel | `@` A `216.198.79.1`, `www` CNAME to the Vercel address |
| `n8n`, `audit` (and formerly `flows`, `leaddesk`, `leasing`, `maintenance`) | Hostinger hosting | `ALIAS` to `<name>.aiopsexpert.com.cdn.hstgr.net.` |
| `apps` | GitHub Pages | CNAME to `bizgrowth.github.io.` |
| `aicontentmultiplyr`, `clientimpactpro`, `agenthub` | Lovable | A `185.158.133.1` plus a `_lovable` TXT record |
| `n8nagent` | An outside server | A `52.146.11.171` |

**Why the main site broke on 2026-11-12 (from the DNS history).** Creating Hostinger subdomains logged "Hosting CDN enabled", and the main domain and `www` then pointed at Hostinger's CDN instead of Vercel. They were pointed back on 2026-11-16. The main Hostinger site for aiopsexpert.com still has its CDN switched on, so **do not create new subdomains through Hostinger's hosting tools, and do not switch CDN on or off, without checking the `@` and `www` records straight afterwards.** Adding a plain DNS record, as done here, did not trigger it.

**If the main site breaks again:** restore the zone from the snapshot taken just before the change in Hostinger's DNS zone editor (snapshots list), or put back `@` A `216.198.79.1` and `www` CNAME `8ec8b765f9abe1a4.vercel-dns-017.com.`.

**To update:** rebuild with `node visualizer/build.mjs`, then replace `public_html/n8n/index.html` (Hostinger file manager, or ask Claude to upload it).

**Note:** the name `n8n` is the usual name people give to a self-hosted n8n instance. If you later host n8n itself at `n8n.aiopsexpert.com`, move this page to another name first (for example `flow`).

The page is one static file: `visualizer/index.html` (about 100 KB). It needs no server code and no database. It loads two things from Google Fonts and falls back to system fonts if they are blocked.

Rebuild it any time with `node visualizer/build.mjs`. The build checks every scenario against the real workflow connections and refuses to write the page if one is wrong.

## Where it can go
aiopsexpert.com is registered and hosted at Hostinger. The main site and `www` point at Vercel. Other subdomains already in use: `notify`, `apps`, `agenthub`, `aicontentmultiplyr`, `clientimpactpro`, `aiopsworflow`. Choose a name that is not on that list, for example `flow.aiopsexpert.com`.

**Recommended: a Hostinger subdomain.** Same pattern as `notify.aiopsexpert.com`.
1. Create the subdomain under the aiopsexpert.com hosting plan.
2. Upload `index.html` to the subdomain's folder.
3. Make sure the DNS record for the subdomain points at the Hostinger server, then turn on SSL and the HTTPS redirect.
4. Open the address on a phone and a laptop and play two scenarios.

Do not touch the existing `@` and `www` records, the mail records (Titan MX, SPF, DKIM, DMARC) or the Resend records.

## After it is live
- Link it from the case study, the Upwork and Fiverr items, LinkedIn and the website.
- The page carries a title, description and share tags, so links preview cleanly.
- Everything on the page is synthetic. If you later add real execution data through "Replay a real run", anything pasted stays in the visitor's browser only, but do not show a real client's execution on a public page.
