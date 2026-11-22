# Publishing the Flow Stage on a subdomain

**Status (2026-11-22): offline on purpose.** The page was published at https://n8n.aiopsexpert.com on 2026-10-18. On 2026-11-16 the owner deleted the DNS records for the Hostinger-hosted subdomains (`n8n`, `flows`, `leaddesk`, `leasing`, `maintenance`) while fixing the main Vercel site, so the name no longer resolves. The page file is still on Hostinger in `public_html/n8n`, and the subdomain still exists there. Nothing is broken. The working public link meanwhile is the Claude artifact: https://claude.ai/artifact/4M65pAFHSY1uxEeyrry2kr

**Why the main site broke (from the DNS history).** On 2026-11-12 Hostinger created several subdomains with its CDN switched on. The zone shows the main domain and `www` then pointing at Hostinger's CDN instead of Vercel. On 2026-11-16 they were pointed back at Vercel. The subdomain records themselves are probably not the cause; the CDN rewriting the main-domain records is. Before bringing the page back, check the main site right after the change and keep the Vercel records for `@` and `www` as they are now (`@` A `216.198.79.1`, `www` CNAME to the Vercel address).

**Options to bring it back without touching the main site**
1. Add only the one `n8n` ALIAS record again (`n8n.aiopsexpert.com.cdn.hstgr.net.`, TTL 300) in the DNS zone editor. Do not use the "enable CDN" button. `audit` still works this way while the main site is fine. Check the main site straight after; delete the record if anything changes.
2. Host the page outside Hostinger (Vercel or GitHub Pages) under a name such as `flow`, so Hostinger's DNS is never involved.
3. Leave it offline and use the artifact link and the MP4.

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
