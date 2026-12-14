# WordPress speed work: run log

Append-only. Add an entry for every step, including failed attempts and corrections. Never edit past entries; add a correction entry instead.

Entry format:
- **Date / site / step**
- **Action** (what was done, and by whom: Claude via REST, or user via Chrome/wp-admin)
- **Result** (verified how)
- **Undo** (how to reverse it)
- **Lesson** (if any)

---

## 2026-11-23 · philipsaccessories.in (WooCommerce, XStore theme, Elementor, Nestify host)

### Access
- **Site blocked by the egress proxy.** Claude could not reach the host until it was added to the environment allowlist. Done on the user's personal Default environment (`add_allowed_hosts`). **Lesson:** every new site needs its host added before anything works. Check with a plain `curl` first; a 403 CONNECT or `ENOTFOUND` means the host is not allowed.
- **WordPress Application Password.** Saved for the host via `request_credential` (basic, username + Application Password). The first two saves returned 401 on `/wp-json/wp/v2/users/me?context=edit`; a third save worked (user account `claude-optimizer`, role Administrator). **Lesson:** verify access with the `users/me` call before any other step. On 401, ask for the credential again. The cause of the first 401s was not confirmed.
- **Undo:** revoke the Application Password and delete the `claude-optimizer` user when the work ends.

### Measurement
- **PageSpeed Insights API:** quota exhausted (limit 0 per day). Not usable.
- **Lighthouse (self-run):** works. Install `lighthouse@12` into a scratch folder with npm, then run with the preinstalled Chromium: `--chrome-path=/opt/pw-browsers/chromium-1243/chrome-linux64/chrome --chrome-flags="--headless --no-sandbox --disable-gpu"`. Use `--preset=desktop` for desktop.
- **Baseline (Lighthouse, homepage, before changes):**
  - Mobile: performance 84, LCP 2.5 s, TBT 330 ms, CLS 0, render-blocking 880 ms, unused CSS 141 KiB, 2,789 DOM elements, main-thread work 5.3 s.
  - Desktop: performance 92, LCP 0.7 s, CLS 0.141.
  - LCP element on both: a **heading (text)**, not an image.
- **Admin-view baseline (logged in, Query Monitor, second load):**
  - Homepage: 10.8 s, 685 queries, 1.0 s DB.
  - Product page (DLC3104U, in stock): 18.6 s, 477 queries, 1.1 s DB. Top callers: `get_option` (151 queries, 0.58 s), `wp_prime_option_caches`, `WP_Post::get_instance`.
  - Object cache: not in use. Query Monitor shows "Not available" because its `db.php` symlink could not be created.
- **Lesson:** logged-in admin timings are the worst case. Logged-out visitors are served from the Nestify CDN cache, so check that separately.

### Plugins and images
- **Converter for Media (`webp-converter-for-media` 6.7.2)** installed and activated. It showed "rewrites_not_executed": Nginx rewrite rules are needed. **Deactivated** again. **Lesson:** on Nginx hosts, check whether a WebP plugin needs server rules before installing it.
- **Smush Pro (3.16.9, was inactive)** activated. User chose CDN off (images stay on our server) and Local WebP as the method.
- **Smush background processing** failed with a loopback error ("Your site seems to have an issue with loopback requests"). Retry did not help. **Nestify fixed it on their side.** Bulk conversion was running at the time of the last check; no WebP copies were served yet. **Pending:** re-check once Smush reports the run as complete, and confirm Local WebP is on.
- **Lesson:** Smush loopback problems on Nestify are fixed by Nestify support, not in wp-admin.

### Redis
- `redis-cache` 3.0.0 is installed and active.
- Redis Object Cache page: **Connection reachable**, filesystem writable, **object cache not enabled** (drop-in not installed).
- **Key prefix:** not shown in Overview or Diagnostics. Diagnostics shows `WP_CACHE_KEY_SALT`, which is a salt, not `WP_REDIS_PREFIX`. User confirmed the prefix is different per site, as on the earlier site.
- **Status:** enabling the cache is **not done**. Waiting for the baseline measurements and the user's go-ahead.

### Plugin and theme updates (available, nothing applied)
- 15 plugins and 1 theme (XStore 9.7.6 → 9.7.12).
- Flagged "Not tested" for WordPress 7.1.5: Combo Offers WooCommerce, Core Web Vitals Booster, PRO Elements, XStore Core.
- CTX Feed needs its own sequence (CTX Feed first, then CTX Feed Pro, then regenerate feeds).
- Contact Form 7 warns about the site's PHP version.
- **Core Web Vitals Booster 1.2.2** is installed. Purpose and settings not yet checked. Check before changing anything else.
- **Pending:** nothing applied. Plan: backup first, then Redis update, then cache, then the rest one at a time with a check after each.

### Chrome browser route
- The Claude in Chrome tools are not connected to this cloud session. The user has to connect through the desktop app (Remote Control folder), and the folder was reported "not_available" even after rename and restart. Not resolved at the time of writing.
- **Workaround that worked:** user runs read-only checks in Chrome from a prompt list, one prompt at a time, and pastes results back. Claude does the analysis and proposes changes.
- **Lesson:** Chrome-only checks can't see HTTP headers or the page source, so use REST and `curl` for those.

### Element Manager
- Opening Elementor > Element Manager redirected back to Elementor > Settings > General. Skipped; the user can check it in their own browser if needed.

### Corrections (wrong claims made earlier, now withdrawn)
- Removing inactive plugins does **not** speed up the site. It's only housekeeping.
- The `mrlightglobal.in` reference is **menu links** to another store, not a third-party script.
- **Autoptimize does not remove unused CSS.** "Optimize CSS Code" minifies, and "Aggregate CSS-files" combines files. Neither removes rules. Unused CSS needs per-page control (Asset CleanUp) or a paid tool.
- The **hero-image preload** used on the flashlights site does not apply here: the LCP element is text, not an image.

### Reference site: philipsflashlights.in (for comparison only)
- Plugins include a custom `pagespeed` plugin (1.3), Smush Pro 3.21.1, Redis Cache 3.0.1, Query Monitor, Insert Headers and Footers.
- Homepage preloads the hero WebP with `fetchpriority="high"`. Images are served from the site's own uploads.
- Earlier optimization steps are not recorded anywhere that Claude can read. The user says they were done mainly in Chrome, in a session named "Session Overflow Issues" that Claude cannot access.
- **Lesson:** record every step as we go. Don't depend on a later reconstruction.

---

## Open items (as of this entry)
1. Smush bulk conversion: re-check WebP serving once Smush reports complete.
2. Confirm Local WebP is on.
3. Core Web Vitals Booster: read its settings.
4. Enable Redis object cache (needs user go-ahead).
5. Plugin and theme updates, one at a time, after a Nestify backup.
6. Element Manager widget scan (optional).
7. Re-run Lighthouse and the admin baselines after each change.

---

## 2026-11-23 13:06 UTC · philipsaccessories.in · scheduled WebP re-check

**Action:** Read-only re-test by Claude (scheduled task `trig_01Q8K1aQog3TFaCjEPWNCFhL`). Nothing changed on the live site.

**Result:**
- Test image `SWV5531-01-2048x2048.jpg`: 111,817 B, `image/jpeg` for both plain and WebP-capable requests. Unchanged.
- Test image `Charger-1024x402.png`: 58,556 B, `image/png` for both requests. Unchanged.
- No `.webp` copy exists for the test image (both `.jpg.webp` and `.webp` naming return 404).
- Homepage: HTTP 200, 617,893 B, 1.34 s (earlier 1.10 to 2.23 s; within normal variation).
- Smush Pro (`wp-smush-pro/wp-smush`): active, version 3.16.9.

**Interpretation:** Smush bulk conversion has not produced serving-ready WebP files yet, or Local WebP is not enabled, or the run is still in progress. The REST API cannot show Smush's bulk progress or the Local WebP toggle, so this can't be told apart from here.

**Pending (needs user, in wp-admin):** confirm Smush > Bulk Smush status and whether Local WebP is on. Nothing is applied until approved.

**Next:** scheduled re-check in 60 minutes.

---

## 2026-11-23 14:14 UTC · philipsaccessories.in · second scheduled WebP re-check

**Action:** Read-only re-test by Claude (scheduled task `trig_01N4v7LCjBMxgn84TN3vjqeN`). Nothing changed on the live site.

**Result:**
- `SWV5531-01-2048x2048.jpg`: 111,817 B, `image/jpeg` for both plain and WebP-capable requests. Unchanged since 11:x UTC.
- No `.webp` copy exists (both `.jpg.webp` and `.webp` naming return 404).
- Homepage: HTTP 200, 0.60 s.

**Interpretation:** Still no served WebP after two checks. The run is either not finished or Local WebP is not enabled. Neither can be checked through the REST API.

**Decision:** Per the task, stopped re-checking. No further automatic checks are scheduled for WebP.

**Pending (user, in wp-admin):**
1. Smush > Bulk Smush: is the run finished, and how many images are done?
2. Smush > Local WebP: is it on?
3. If it's on and the run is done but the images are still not served, that points to the host's rewrite rules for Nginx (see the Converter for Media error earlier). Ask Nestify.

---

## 2026-11-24 · philipsaccessories.in · Smush scoped to used images

**Incident:** Bulk Smush overloaded the server and took the sites down. The user stopped it. Both sites recovered; the homepage was at about 2.3 s afterwards, against 0.6 s before.

**Cause:** the bulk run worked through all 1,067 Media Library items, most of them unattached and unused.

**Decision:** process only images that live pages actually use, one attachment at a time, in batches, with a site check after each batch. Bulk Smush is not used.

**Finding:** Media Library bulk actions contain only Delete. Smush's per-image actions are in the Smush column (**Smush | Ignore**). Smush's Smush filter has four views: All images, Not processed, Bulk ignored, Failed Processing.

**Used-image list:**
- Crawled 95 public pages from the sitemaps (read-only).
- 432 unique image files found on those pages. 336 matched to a Media Library item by file name; 96 did not (mostly Amazon-hosted `_SL1500_` images and a few older files, not in the Media Library).
- Those 336 file names correspond to **289 unique Media IDs**. Saved to `used_media_ids.txt`, with the file names in `used_image_files.txt` and the pages in `pages_crawled.txt`.
- **Correction:** the commit message for `a49e5b6` says 336. The correct count is 289 IDs (336 file names).

**Media library fact:** `/wp-json/wp/v2/media` reports 1,067 items, but the crawl fetched 895 (page 11 kept returning an error). The matching is therefore incomplete. Re-check the missing items if needed.

**WhatsApp-named files:** only one used file has a WhatsApp name: `WhatsApp-Image-2026-11-11-at-4.10.31-PM.jpeg`. Recommendation: keep the URL, and set its title and alt text. Renaming live files breaks URLs and Elementor references, so don't rename them.

**Plan:** a Chrome prompt with all 289 IDs, batches of 20, a 3 s pause between images, a homepage check after each batch, and a stop on any error. Pending: the user runs it from the desktop app's Chrome connection (not yet working).

**Pending user approval:** running the Chrome batch (it changes the live site's attachments).

---

## 2026-11-24 · philipsaccessories.in · single-image Smush test (ID 506): stopped

**Action:** user, in Chrome, read-only checks plus two clicks on the Smush link for `Image-post-4.jpg` (ID 506) in Media > Library List view.

**Result:**
- The Smush link is a `#` link handled by the page's script. Neither click started anything. No request reached the server, and the status stayed "Not processed".
- The homepage took about 21.7 s to finish loading in a new tab (server started responding after 3.4 s). No 502/503 errors.
- Claude's own measurements afterwards: homepage HTTP 200, TTFB 1.14 s then 0.32 s, total 2.34 s then 0.34 to 0.56 s. wp-admin login page 2.49 s.

**Decision:** pause all Smush work on this site. No batch run until the list-page Smush link works and a slow homepage load has an explanation.

**Open questions:**
1. Why the list-page Smush link is dead: a stuck page script, a plugin conflict, or Smush's own JavaScript failing on this page. A reload of the page may help. Untested.
2. Why the browser saw a 21.7 s load while the server responded in 0.3 to 0.6 s afterwards. Candidates: a slow first request after the overload, or Nestify's CDN or cache state.
3. Ask Nestify for the server's load and resource history for the time of the Smush overload, and for their recommended way to run Smush on this plan.

**Status of Smush on this site:** 12 of the 289 used-image IDs are already smushed (133, 504, 505, 5476, 6204, 6461, 7577, 7581, 7607, 7690, 7782, 7866). 276 are queued in `run_queue.txt`, none processed.

---

## 2026-11-24 · philipsaccessories.in · Bulk Smush restarted by user (against the pause)

**Observed (user screenshot):** Smush dashboard shows Bulk Smush running on the whole library at 18% (182 of 965 images), started by the user after the pause. Dashboard also shows 1,053 images smushed, 34.1 MB saved (60.0%), Smush mode Super, Local WebP-related bulk conversion active.

**Action requested:** user to click CANCEL on the Bulk Smush progress bar immediately.

**Claude's check after the restart:** homepage HTTP 200, TTFB 1.12 s then 0.33 s, total 2.40 s then 0.58 s. Not down, but the bulk job is still adding server load until cancelled.

**Open points:**
1. The dashboard's 1,053 "images smushed" conflicts with the list-view statuses (many used images show "Not processed"). Possible explanation: Smush counts attachment files and sizes differently from list rows, or an earlier bulk run covered most of the library. Needs a check of the Smush dashboard after cancel.
2. Bulk Smush is the operation that overloaded the server. It stays off until Nestify confirms the server can take it.

---

## 2026-11-24 08:41 UTC · philipsaccessories.in · monitoring check during Bulk Smush (user let it run)

| Page | Try | HTTP | TTFB | Total |
|---|---|---|---|---|
| Homepage | 1 | 200 | 1.16 s | 2.44 s |
| Homepage | 2 | 200 | 0.34 s | 0.59 s |
| Homepage | 3 | 200 | 0.34 s | 0.35 s |
| wp-login.php | 1 | 200 | 16.64 s | 16.89 s |
| wp-login.php | 2 | 200 | 5.69 s | 5.95 s |
| wp-login.php | 3 | 200 | 7.40 s | 7.65 s |

**Stop rule triggered:** wp-login.php took over 5 s on three consecutive tries (threshold: two). Advised the user to CANCEL the bulk run immediately. Homepage still fast, no 5xx or timeouts.

**Smush progress:** not visible via REST. Plugin status check returned HTTP 200.

**Pending:** user to confirm the cancel and report Smush's progress count.

---

## 2026-12-12 · philipsaccessories.in · SEO: Rank Math installed, activation failed

**Diagnosis from live pages (read-only):**
- Homepage title: "The Mobile Accessories – Philips" (brand only, no product words).
- Homepage has **no meta description tag**, so Google builds the snippet from page text (the keyword list seen in search).
- Tag archive `/product-tag/mobile-accessories/` title is duplicated: "Mobile Accessories – The Mobile Accessories – Philips". It's a thin archive page that appears in search.
- Canonical tags fine. Homepage has two `<h1>` elements.
- Site title (WP settings): "The Mobile Accessories - Philips", no tagline. Front page is page ID 11.
- No SEO plugin active before this work (only Site Kit and Insert Headers and Footers).

**Rank Math:**
- User reported installing and activating Rank Math Pro. REST showed both `seo-by-rank-math` (1.0.284) and `seo-by-rank-math-pro` (3.0.126) **inactive**.
- Activation attempt via REST for the free plugin returned **HTTP 500** with an empty body (PHP error during activation). Pro was not attempted, since it needs the free plugin active.
- Homepage still HTTP 200 (about 2.4 s total) after the failed attempt.
- No further retries, to avoid adding load.

**Pending (user):** activate Rank Math free in wp-admin and copy any error message; otherwise ask Nestify for the PHP error log. Then draft and approve homepage title and description before setting them.

---

## 2026-12-12 · philipsaccessories.in · hosting changed: Nestify → Cloudways

**Reported by user:** the site is no longer on Nestify; it's now on Cloudways.

**Impact:**
- Nestify-specific steps in the skill are no longer valid for this site: Nestify panel settings, Nestify CDN (`nestify-cdn-cache` header), Nestify support requests for loopback and Smush, and Nestify's Redis prefix setup.
- The earlier Smush loopback fix came from Nestify, and so did the overload context. The Cloudways environment is unverified.
- Rank Math activation fails with "fatal error" on the current host. PHP version and memory limit on Cloudways are not yet known.
- Server header observed from Claude: `cloudflare` (the CDN in front of the site).

**Pending (user):** Site Health > Info > Server (PHP version, memory limit). Cloudways console for the application's PHP version and error logs.

## 2026-12-12 — SEO state check after Yoast activation (read-only)
- Yoast SEO `wordpress-seo` 29.0: active. Rank Math free and Pro: inactive (activation fails on CTX Feed Pro conflict).
- Homepage `/`: HTTP 200, 4.45 s. `<title>`: "Home Philips Accesories - The Mobile Accessories - Philips". No meta description.
- Spelling "Accesories" appears in the live title (3 occurrences across the homepage HTML); source not yet identified (site title / Yoast template).
- Tag archive `/product-tag/mobile-accessories/`: HTTP 200, 2.37 s. `<title>`: "Mobile Accessories Archives - The Mobile Accessories - Philips". No meta description.
- Homepage H1: "Cables for Fast Charging and Data Synchronization". Homepage topics seen: travel adapters, GaN chargers, power banks, cables.
- No changes made to the live site. Waiting for approval of the proposed title, description, and archive noindex.

## 2026-12-12 — Homepage SEO title and description applied (Yoast)
- Target: homepage = static page ID 11 (slug home-philips-accesories). Yoast fields `_yoast_wpseo_title` and `_yoast_wpseo_metadesc` set via REST on the page.
- Undo values (before): title "" and metadesc "" (both were empty; the site used the Yoast template before).
- New title: "Buy Philips Chargers & Cables | The Mobile Accessories - Philips"
- New description: "Buy Philips GaN chargers, data cables, charging cables, power banks and travel adapters online in India. Official store with secure checkout."
- Verified on live homepage: `<title>` and `<meta name="description">` show the new text.
- Not changed: page H1/content, the "Accesories" spelling in page content (if any), the tag archive, Rank Math.
- Next (needs approval): tag archive title and noindex.

## 2026-12-12 — Registered symbol added to homepage SEO fields
- Per user request, "Philips" now carries ® in both fields (matches the flashlight SERP style).
- Title: "Buy Philips® Chargers & Cables | The Mobile Accessories - Philips®"
- Description: "Buy Philips® GaN chargers, data cables, charging cables, power banks and travel adapters online in India. Official store with secure checkout."
- Verified on live homepage. Previous values (for undo): title "Buy Philips Chargers & Cables | The Mobile Accessories - Philips"; description without ®.

## 2026-12-12 — Tag archive title and noindex: blocked on REST, user action needed
- Target: product tag "Mobile Accessories" (term id 203, 28 products, /product-tag/mobile-accessories/).
- Yoast term SEO fields (title, noindex) are not exposed by the WP REST API on this site. Checked: term REST record has only b2bking meta; yoast/v1 is read-only. Not changed by API.
- Steps for user in wp-admin: Products > Tags > Mobile Accessories > Yoast SEO section: SEO title "Mobile Accessories | The Mobile Accessories - Philips®", meta robots noindex = yes, Update.
- Status: pending user action. Verify live page after.

## 2026-12-12 — Tag archive title and noindex applied (done by user in Chrome, verified by Claude)
- Product tag "Mobile Accessories" (term 203) edited in wp-admin via Claude in Chrome (user-run prompt).
- Yoast SEO title: "Mobile Accessories | The Mobile Accessories - Philips®"
- Yoast "Allow search engines to show this content?" = No (noindex). Slug, name, description unchanged.
- Verified live at /product-tag/mobile-accessories/: `<title>` matches; `<meta name='robots' content='noindex, follow'>` present. HTTP 200.
- Other tags and products not touched.
- Note: Yoast's label for the noindex control is "Allow search engines to show this content in search results?" in this version.

## 2026-12-12 — "Do the rest" pass: read-only checks
- Plugin inventory (REST): 46 plugins. Active list includes redis-cache 3.0.0, wp-smush-pro 3.16.9, breeze 2.6.7, wordpress-seo 29.0, elementor 4.4.3, woocommerce 11.2.3, pro-elements 3.31.2, et-core-plugin 5.7.6, pagespeed 1.2.2. Inactive: autoptimize 3.1.17, object-cache-pro 1.26.1, webp-converter-for-media 6.7.2, rank-math 1.0.284 and pro 3.0.126, and several WP All Import/Export add-ons.
- Active theme: xstore-child 1.0 (parent XStore). REST does not report update availability; updates need wp-admin.
- Homepage 200 in 2.5 s; wp-login.php 200 in 1.7 s (no overload seen at this moment).
- WebP check on 5 sample JPEG uploads (2026/05 and 2026/11): no .webp files exist (404 on `file.jpg.webp`), and Accept: image/webp returns the original JPEG. Local WebP is not serving WebP for these files.
- Not changed: no plugin updates, no Redis enablement, no Rank Math removal, no Smush changes. These need wp-admin (or Chrome) and user approval.

## 2026-12-12 — Product SEO titles and descriptions applied (71 published products)
- Source: seo/product_seo_proposal.csv (full product names, model codes removed, no mid-phrase cuts).
- Method: Yoast fields `_yoast_wpseo_title` and `_yoast_wpseo_metadesc` written via REST on each product (71/71 confirmed in response).
- Undo: before values were empty for all 71 (checked earlier in this session).
- 3 titles remain over 60 characters because the full product name is that long. Google will truncate them.
- Verified on sample product pages (see live check below).

## 2026-12-12 — Decision: leave Rank Math alone
- User decision: Rank Math (free 1.0.284 and Pro 3.0.126) stays as it is. Not removed, not activated.
- Yoast SEO 29.0 remains the active SEO plugin.

## 2026-12-12 — Branded SERP check against ideal setup (read-only)
- Organization schema on homepage: present, name and logo set. No sameAs (social links are on the page but not in the schema).
- Social links on the page: Facebook and Instagram (mobileaccessoriesphilips) present. A YouTube link points to @PhilipsFlashlights (the other store's channel). Needs review before it is added to sameAs.
- Product pages: no Product schema (no offers, price, availability, or rating). Breadcrumb and WebPage schema present. This blocks product rich results and shopping cards.
- google-listings-and-ads 3.12.0 is active. Merchant Center connection status not checked.
- Sitelinks are chosen by Google; not controlled by Yoast.
- Not changed.

## 2026-12-12 — Product schema check on product pages (read-only)
- Checked 3 live product URLs (from the REST list): no "@type":"Product" in JSON-LD and no microdata itemtype for Product on any of them.
- Output present on product pages: Organization, WebSite, WebPage, BreadcrumbList, ImageObject, SearchAction. Source appears to be Yoast.
- Price markup exists in HTML (woocommerce-Price classes), so prices are in the page but not in schema.
- Plugins active that could affect schema: woocommerce 11.2.3, b2bking 4.7.10 (wholesale, has a price-table feature), facebook-for-woocommerce 3.7.9, webappick woo-feed 8.0.32. No Yoast WooCommerce add-on is installed.
- Cause not confirmed. Next: find which plugin/theme removes or blocks Product schema (B2BKing and XStore are the likely candidates).

## 2026-12-12 — B2BKing: impact assessment before disabling (read-only)
- Two B2BKing plugins are active: b2bking-wholesale-for-woocommerce 4.7.10 and b2bking 5.6.10.
- Users (15): 11 customer, 3 administrator, 1 shop_manager. No B2B or wholesale roles.
- Products (71 published): no non-empty B2BKing rule meta. Categories: no B2B rule meta in the list checked.
- Homepage loads B2BKing assets on every page: public.min.js 110 KB, style.min.css 15 KB.
- Product pages reference B2BKing 54 times (price table and hooks in the markup).
- B2B account page exists (page id 4852, b2b-account). It would stop working if B2BKing is off.
- Not changed. Waiting for approval. Plan: take a Cloudways backup, disable both B2BKing plugins, then test product price, add to cart, checkout (test order), and product schema on a product page.

## 2026-12-12 — B2BKing deactivated (approved by user after Cloudways backup)
- Backup: user reports Cloudways manual backup completed before this change (not verified by Claude).
- Deactivated via REST: b2bking-wholesale-for-woocommerce/b2bking (B2BKing Core 4.7.10) and b2bking/b2bking (B2BKing Pro 5.6.10). Both now inactive.
- Post-change checks (live, no test order):
  - Homepage HTTP 200, 5.3 s (earlier 2.5-4.5 s; single sample, variable).
  - Product page HTTP 200, 2.4 s, prices present (41 rupee markers).
  - Product schema: still NOT present. B2BKing was not the cause.
  - /b2b-account/ HTTP 200 (still loads as a page).
  - /cart/ HTTP 200. /checkout/ HTTP 302 (anonymous request, empty cart session; not a test of the real checkout).
- Not done: test order, add-to-cart test in a real session. Recommend testing with a real browser session.
- Product schema cause remains open.

## 2026-12-12 — XStore theme schema check (read-only)
- Product page HTML: no schema.org microdata (no itemtype, no itemprop). XStore scripts reference schema.org only as URLs. The theme does not appear to output Product markup.
- XStore theme options are not readable via REST. Checking them needs wp-admin (Chrome prompt).

## 2026-12-12 — XStore and Yoast schema settings (user check via Chrome, read-only)
- XStore Theme Options search: "schema", "structured data", "rich snippets", "microdata", "JSON-LD" all returned no results. No schema option in XStore.
- Yoast > Search Appearance > Content Types > Products: Schema page type = "Web Page (default)". Show products in search results = on. Not changed.
- Conclusion: neither setting explains the missing Product schema. Yoast's page-type setting affects the WebPage node only.
- Likely cause: a plugin filter removing WooCommerce Product JSON-LD. Candidates: facebook-for-woocommerce 3.7.9, google-listings-and-ads 3.12.0, woocommerce-google-analytics-integration 2.5.1, webappick woo-feed 8.0.32 / pro 8.0.21.
- Not changed. Next step needs approval: test on a Cloudways clone or staging, one candidate plugin at a time.

## 2026-12-13 — Search Console sitemap check (read-only)
- sitemap_index.xml: HTTP 200, lists post, page, product (and other) sitemaps. Also 200 to a Googlebot user agent. robots.txt points to it.
- Child sitemaps have URLs: post 12, page 17, product 74 (includes /shop/ and /product/offer/). product-sitemap.xml has 71 image entries.
- Search Console showed "couldn't fetch", then "not shown fetched" with 0 discovered pages. Files are reachable from here, so this points to Search Console processing lag or the wrong property. To check: confirm the property is https://philipsaccessories.in/ (URL prefix) and resubmit sitemap_index.xml.
- Sitemap response carries X-Robots-Tag: noindex, follow. This is normal for Yoast sitemaps. Homepage and product pages do not carry it.

## 2026-12-13 — Child sitemap fetch check (Search Console shows "Couldn't fetch" on all 12)
- Search Console (user read): sitemap_index.xml processed successfully, last read 12/13/26. All 12 child sitemaps: Couldn't fetch, 0 discovered URLs.
- Child URLs tested from here (plain and Googlebot user agent): all 12 return 200 text/xml. Covered: author, brand, category, etheme_mega_menus, etheme_slides, page, post, product, product_brand, product_cat, product_tag, staticblocks.
- Server responses: Cloudflare in front (Cf-Ray present, cache DYNAMIC). No X-Robots-Tag on child sitemaps was checked for all 12 (only on sitemap_index.xml).
- Test does not prove Google's IPs are allowed. Cloudflare can block verified bot IPs or rate-limit them even when user agent tests pass.
- Next: resubmit once, wait 24-48h. If still failing, check Cloudflare security events for blocked Googlebot requests (needs Cloudflare account access).

## 2026-12-13 — Cloudflare check for sitemap fetch failures (user read via Chrome, read-only)
- Googlebot (user agent match, last 7 days): 2 Block events (2026-12-08 France, 2026-12-10 US) by Cloudflare Managed Free Ruleset, "Wordpress - Broken Access Control, File Inclusion". All other Googlebot events: Skip (reached origin).
- No Googlebot challenge or rate-limit events. Googlebot identified by user agent only; not verified by IP.
- Other blocks: mostly 93.123.109.105 (NL) on the same managed rule, not Googlebot.
- Custom rules: "Allow Meta, Google & Payment Webhooks" (order 1), "Challenge Scraper Query Floods" (order 2). Rate limiting 0 of 1 used. Bot Fight Mode off. AI Labyrinth off. Enabled state of each custom rule not confirmed.
- Conclusion: Cloudflare blocks do not explain "Couldn't fetch" on all 12 child sitemaps. Nothing changed in Cloudflare.
- Next: resubmit sitemap_index.xml, recheck in 24-48h. If still failing, check Crawl stats for failed Googlebot requests.

## 2026-12-13 — Sitemap resolved in Search Console
- sitemap_index.xml: Status Success, Last read Dec 13 2026, Discovered pages 165 (was 0 earlier today).
- Child sitemaps were "Couldn't fetch" in the earlier read; they now feed into the 165 total. Individual child counts not re-read.
- Old /sitemap.xml row (Apr 2025) remains; URL 301-redirects to /sitemap_index.xml. Cannot be removed in Search Console; harmless.
- Next: watch Pages report for indexing progress over the next few weeks.

## 2026-12-14 — Speed check: Lighthouse mobile + direct TTFB (read-only)
- Homepage mobile: score 63. FCP 4.8 s, LCP 5.2 s, Speed Index 9.6 s, TBT 0 ms, CLS 0. Root document 3,380 ms. Total page weight 6,747 KiB. Main-thread work 7.3 s (Style & Layout 2.9 s, Other 3.3 s). Unused CSS est. 140 KiB.
- Product page mobile: score 64. FCP 4.2 s, LCP 5.2 s, Speed Index 8.8 s. Root document 3,120 ms. Page weight 726 KiB. Main-thread 6.2 s (Style & Layout 1.7 s). Unused CSS est. 137 KiB.
- Direct TTFB from this container (3 samples, homepage): 2.7-3.4 s. Cloudflare cache status DYNAMIC (page not cached at the edge).
- Causes (ranked): (1) server response 2.7-3.4 s before any paint, (2) style/layout and unused CSS ~140 KiB, (3) homepage image weight 6.7 MB.
- Lighthouse: 3 third-party hosts were blocked by the sandbox proxy (android.clients.google.com, mrlightglobal.in, static.cloudflareinsights.com). Affects those scripts only.
- Not changed.
