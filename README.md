# hksports-app — 港體育 web app (parallel build)

New application for 港體育 / HK-China Sports Express, built **in parallel** with the
existing static site. The static site (`eva318chan/hkcn-sports-news` → hksports.hk)
keeps running and publishing untouched until this app passes parity and is
switched over. News site (`hkcnexpress.com`) is out of scope for this repo —
it has its own app (`hkcn-news-app`) and its own table (`articles`).

**Sports articles live in a separate table, `sports_articles` — never the news
`articles` table.** Same Supabase project, same R2 token, same INGEST_SECRET,
same Google OAuth client — but a separate app, a separate table, a separate
R2 bucket (`hksports-images`).

Plan: `~/workspace/goals/hkcn-news-sites-backfill-and-scheduled-updates/files/hksports-r2-db-migration-plan.md`

## Architecture

```
Reader → Vercel (hksports-app)
  ├── api/article-page.js (HOME_SHELL) homepage shell, server-rendered (#180; index.html deleted)
  ├── assets/app.js                    homepage: calls /api/articles, not data/*.json
  ├── api/articles.js                  list / paginate / filter (sport) / search
  ├── api/article.js                   one article as JSON
  ├── api/article-page.js              /a/<id>.html — server-rendered, og tags in HTML
  ├── api/meta.js                      dates + counts (replaces data/manifest.json)
  ├── api/sitemap.xml.js / rss.xml.js  generated live from the store
  ├── api/ingest.js                    POST with x-ingest-secret — the pipeline write path
  ├── api/ingest-image.js              POST with x-ingest-secret — pipeline image upload to R2
  ├── lib/r2.js                        SigV4 S3 PUT helper (shared by ingest-image)
  ├── admin/index.html                 admin UI (Google SSO, see below)
  ├── admin/batch/index.html           batch images admin UI (manual testing for now, see below)
  ├── api/admin/batch.js               Gemini Batch API image generation (see below)
  └── api/admin/*                      admin API (all routes require the Google SSO session)
        ├── Supabase Postgres (sports_articles table) — DATABASE ONLY
        └── Cloudflare R2 (images.hksports.hk) — PRIMARY IMAGE STORE
```

**Images are R2, not Supabase Storage** (same decision as the news app):
R2 free tier is 10 GB storage with free egress; Supabase Storage free tier is
1 GB with $0.09/GB egress over that. A public sports site's cost is image
traffic, so images and the database stay separate — one side blowing up cannot
take the other down. Same split as Project 1943 (video in R2, DB stores the
reference). Supabase is database only in this app; no Supabase Storage bucket
is used or needed.

## Data seam (env-only switch, no code change)

`lib/data.js` is the single seam:

| | Seed mode (staging, now) | Live mode (after setup) |
|---|---|---|
| Articles | `data/seed.json` (empty until the seed phase runs `scripts/migrate.mjs`) | Supabase `sports_articles` table via REST (`SUPABASE_URL` + `SUPABASE_SERVICE_KEY`) |
| Design images | stored `image_url` as-is (no local copies in this repo) | `https://images.hksports.hk/design/202611/<file>` (`R2_PUBLIC_BASE_URL`) |
| Other images | source `og:image` hotlink, unchanged | same |

When the env vars appear, the app switches automatically. Nothing else changes.

## Sports differences from the news app

- **Table**: `sports_articles` (with `sport`, not `category`; `source_name` /
  `source_url` from a plain-string `source`; `image_prompt` included from day
  one — the news app needed a second migration 002 for it).
- **`sport` filter**: 22 keys — the 6 the old `app.js` missed (cricket,
  handball, f1, motorsport, baseball, bowling) are included, so their 29
  articles filter and label correctly instead of falling back to "others".
- **No-image rule (2026-10-30, sports only)**: an article with no image gets
  **no hero block at all** on the article page and **no thumb** on the
  homepage card — never a noimg 🏅 placeholder (unlike the news site). A
  failed image load removes the whole homepage thumb; on the article page it
  replaces the `<img>` with a noimg div, exactly like the live static pages.
- **`image_url` is `null` when empty** (not `""`); the 3 old `""` rows are
  normalised to null at seed/ingest time.
- **No captions**: sports article HTML has no image captions, so the seed
  does not scrape them (the `image_caption` column is kept nullable for the
  future).
- **No backlink**: the live article pages have no "← 港體育" backlink (the old
  README/cron were wrong about this); this app does not add one.

## Env vars (Vercel → hksports-app → Settings → Environment Variables)

| Var | Required | Notes |
|---|---|---|
| `SUPABASE_URL` | for live DB | same project as the news app: `https://xagpbfihzzkaarkznjax.supabase.co` |
| `SUPABASE_SERVICE_KEY` | for live DB + ingest | service_role key — **server-side only, never in the browser or repo** |
| `R2_PUBLIC_BASE_URL` | for live images | `https://images.hksports.hk` once the custom domain is connected; r2.dev URL before that |
| `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` / `R2_ENDPOINT` | for `/api/ingest-image` | same account-wide token as the news app (`hkcn-news-upload`, All buckets); `R2_BUCKET` is `hksports-images` |
| `INGEST_SECRET` | for publishing | **same value as the news app** (shared secret, type `plain` so the pipeline can read it back via the Vercel API) |
| `GEMINI_API_KEY` | for batch images | Gemini API key — server-side only, never in the browser or repo. The batch endpoint reads it from env; if it is missing, Generate fails with a clear message telling the admin to set it in Vercel. **Not set yet (2026-11-14) — add the same key as the news app.** |
| `GOOGLE_CLIENT_ID` | for admin sign-in | same OAuth client as the news app (`hkcn-news-admin`, public id, not a secret); the client must also allow the origins/redirects for `https://hksports-app-eva318chan.vercel.app` and `https://hksports.hk` |
| `ADMIN_EMAILS` | for admin sign-in | comma-separated allowlist of Google accounts allowed into `/admin/` (`eddiehlk@gmail.com,eva318.chan@gmail.com,bob318@gmail.com`) |
| `ADMIN_SESSION_SECRET` | for admin sign-in | **a new random value, different from the news app's**; HMAC key for the admin session cookie — server-side only, never in the browser or repo |
| `SITE_URL` | optional | defaults to the request host; set `https://hksports.hk` in production |

No secret, token or key is in this repo. See `.env.example`.

## Admin (`/admin/`)

The admin lives in this same project (no separate app). It manages the
articles in Supabase: create a new article, list/search (paginated, newest
first, all statuses), edit an article's titles, summaries, tags, **sport**,
image URL and status, unpublish (status `draft` — hidden from the public
site), and delete (the UI confirms first). Articles have no full body
column — the editable text is `title_*` / `summary_*` in en/zh_hant/zh_hans,
and the article page renders the summary as its content.

**Admin API — create / update without touching the DB.** `POST
/api/admin/articles` creates an article and `PATCH
/api/admin/articles?id=<slug>` updates one; both need the admin Google SSO
session (401 without it) and return 503 in seed mode (no database to write
to). Create payload:

```json
{ "slug": "20261113-example-sport",
  "title_zh_hant": "標題", "title_en": "Title",
  "summary_zh_hant": "摘要…", "tags_zh_hant": ["足球"],
  "sport": "football", "status": "published",
  "source_name": "香港電台", "source_url": "https://…",
  "image_url": "https://…", "image_prompt": "AI 設計圖 prompt…" }
```

Only a title (`zh_hant` or `en`) is required. `slug` is optional — when
omitted it is auto-derived from the English title (lowercase letters, digits
and hyphens only; dots are rejected with 400). `published_at` defaults to
now; `status` defaults to `published` (`draft` unpublishes); `sport` must be
one of the 23 sport keys and defaults to `others`. Creating with a slug that
already exists returns 409 and never overwrites — use PATCH to update. PATCH
accepts the same fields (plus `image_r2_key`, `image_caption`,
`footer_note`); omitted fields are left unchanged. `image_prompt` is stored
from day one (the column is in the initial migration). `extra_images` is an
optional array of up to 10 `{url, caption}` objects for additional real photos
(the hero image stays in `image_url` / `image_caption`); it needs migration
`supabase/migrations/002_extra_images.sql` applied in the Supabase SQL Editor
first, and renders below the summary on the article page. `body` is an
optional `{en, zh_hant, zh_hans}` object of paragraph strings (paragraphs
separated by a blank line), the full article text; it needs migration
`supabase/migrations/003_body.sql` applied in the Supabase SQL Editor first,
and renders below the summary (above the extra images) on the article page.
Articles without a body render exactly as before.

**The automated pipeline keeps using `POST /api/ingest` with
`INGEST_SECRET`.** The cron cannot hold a Google SSO session, so the admin
API is for human / admin use only — pipeline publishing is unchanged (see
Publishing below).

**Batch images (2026-11-14, same as the news app).** The batch image
function lives on its own page, `/admin/batch/` (linked from the main admin
page's top navigation as "Batch images（批量生圖）", with a link back to
`/admin/`), and generates AI design images with the Gemini Batch API — the
only image-generation path. Manual flow: the admin selects articles, clicks
Generate, clicks Check, reviews the images and approves — the user controls
every step. **Auto flow is PAUSED (user decision 2026-11-14): no pipeline
step calls auto-submit and no cron calls auto-poll, so nothing generates or
approves itself until the user is satisfied with manual testing and says
the word.** When it is switched on, the wiring is the same as the news app
(pipeline step 5F auto-submit + a 5-minute auto-poll cron), with the same
3-attempt retry cap and the same auto-approve behaviour.

**Own tables, own batch.** The sports endpoint
(`POST /api/admin/batch`, the 12th and last Vercel function on this
project) reads and writes only its own tables — `sports_image_batches`,
`sports_image_batch_items`, `sports_batch_logs` (run
`sql/001-sports-batch-tables.sql` + `sql/002-sports-batch-logs.sql` once in
the Supabase SQL Editor) and `sports_articles`. It never touches the news
app's `image_batches` / `image_batch_items` / `batch_logs` / `articles`.
`gemini_model_prices` and `gemini_credit_topups` are shared with the news
app (same prices, same Gemini key, same HK$160 prepaid credit), so the
credit tracker on this page counts BOTH sites' batch spend. Images go to
this project's own R2 bucket (`hksports-images`) via `lib/r2.js`.

**Prerequisites before the first Generate works:** (1) the two SQL files
above have been run in the Supabase SQL Editor; (2) `GEMINI_API_KEY` is set
in Vercel → hksports-app → Environment Variables (same key as the news
app — not set yet as of 2026-11-14, so Generate currently fails with a
clear 503 telling the admin to set it).

**Auth is Google SSO only — no passwords.** The admin page shows a Google
Sign-In button (Google Identity Services); the ID token is sent to
`/api/admin/auth/callback`, which verifies it with Google, checks the email
against `ADMIN_EMAILS`, and sets a signed httpOnly session cookie (HMAC with
`ADMIN_SESSION_SECRET`, 7 days). Every `/api/admin/` route shares that one
auth check (`lib/admin-auth.js`); unauthenticated requests get 401 and
never see article data. If any of `GOOGLE_CLIENT_ID`, `ADMIN_EMAILS` or
`ADMIN_SESSION_SECRET` is missing, sign-in fails closed. **Lesson from the
news app (2026-11-13): the OAuth client needs the JavaScript origins
registered as well as the redirect URIs — and the admin page redirects
apex → www, so BOTH `https://hksports.hk` and `https://www.hksports.hk`
must be registered, or sign-in fails with `origin_mismatch`.** Sign-in is
not testable without a real allowlisted Google account — staging verification
covers only the unauthenticated behaviour (`/admin/` shows the sign-in, not
data; `/api/admin/articles` returns 401).

**Public site only shows `published` rows.** `/api/articles`, `/api/article`,
`/a/<id>.html`, sitemap and RSS all filter `status=eq.published` (and seed
mode filters drafts too), so setting an article to `draft` unpublishes it
everywhere at once.

**Logout is server-side, not an endpoint of its own.** The session cookie is
HttpOnly, so JavaScript cannot clear it — the old `document.cookie` clear
never worked (the session stayed valid until expiry). The admin page POSTs
`{ action: "logout" }` to `/api/admin/auth/callback`, which expires
`hksports_admin_session` with `Max-Age=0`. No separate logout endpoint exists —
the existing callback handles it, deliberately, to stay under Vercel's
12-serverless-functions-per-deployment Hobby limit.

**Web Analytics.** Enabled on the Vercel dashboard (Hobby free: 50,000
events/month, 30 days history). No npm package is installed — this site has
no build step. Instead the pages carry exactly what `@vercel/analytics` v2
`inject()` does in production: the `window.va` stub plus `<script defer
src="/_vercel/insights/script.js">` (in `index.html`, `admin/index.html`,
and the article template in `api/article-page.js`).

## Still missing — dashboard steps for the user (Supabase + R2)

**Supabase (database only)** — the `sports_articles` table is created by the
user's browser (no DB password is available to agents):
1. Supabase Dashboard (project `hkcn-news`, Singapore `ap-southeast-1`) →
   SQL Editor → paste `supabase/migrations/001_sports_articles.sql` → Run.
   This creates the `sports_articles` table, indexes, RLS (public read of
   `published` rows only) and the `sports_meta()` function. It does **not**
   touch the news `articles` table.
2. Project Settings → API → copy the Project URL → `SUPABASE_URL`, and the
   `service_role` key → `SUPABASE_SERVICE_KEY` (never the `anon` key for writes).
3. Load the seed: `SUPABASE_URL=… SUPABASE_SERVICE_KEY=… node scripts/migrate.mjs --to-supabase`
   (upserts by `(site, slug)`, safe to re-run). Verify row count = 1,077.
4. Paste the two values into the Vercel env vars above and redeploy.

**Cloudflare R2 (images)**:
1. Cloudflare Dashboard → R2 Object Storage → Create bucket `hksports-images`
   (Standard, Automatic — same as the news bucket). The existing account-wide
   token works; no new token is needed.
2. R2 → Custom Domains → Connect Domain → `images.hksports.hk` (hksports.hk
   DNS is already on Cloudflare, so no zone move is needed).
3. Set `R2_PUBLIC_BASE_URL=https://images.hksports.hk` in the Vercel env
   vars and redeploy. Before the custom domain is connected, use the bucket's
   r2.dev public URL.
4. R2 **write** credentials (S3-compatible API token) go to the Bella
   publishing pipeline, not to this web app. This app never uploads images
   directly — uploads go through `POST /api/ingest-image`.

## Publishing (after cutover — not active yet)

Each 2-hour pipeline run: search → rewrite → generate AI design image if needed
→ upload image to R2 (`design/YYYYMM/<file>`) → `POST /api/ingest` with
`x-ingest-secret` and the article JSON → verify the live `/a/<id>.html` URL.
No Git commit, no Vercel deployment. `POST`ing the same `id` again updates the
article (dedupe by `(site, slug)`). `DELETE /api/ingest?slug=<id>` (same secret)
removes one article.

**Image upload (`POST /api/ingest-image`, same `x-ingest-secret` auth as
`/api/ingest`).** The pipeline's route for design images into R2 — the cron
cannot hold a Google SSO session, so admin endpoints are unusable by it, and
the R2 credentials are only readable by serverless functions at runtime.
Body: `{ key, sourceUrl }` (the function fetches the image and PUTs it to R2)
or `{ key, contentBase64, contentType }` (direct upload). The key must match
`^design/YYYYMM/<name>.(jpg|jpeg|png|webp)$` **or** `^assets/<path>.(jpg|jpeg|png|webp)$`
(the second prefix is for the 9 self-hosted images, one-time backfill) —
anything else is rejected with 400. Response: `{ ok:true, key, url, bytes }`
where `url` is `R2_PUBLIC_BASE_URL + "/" + key`; the article is then ingested
with `image_url` = that URL and `image_r2_key` = the key. Uploads are
idempotent, so re-uploading the same key is safe. If the upload fails, the
pipeline keeps the old behaviour (image served from the old site's live URL,
logged as "待 R2 backfill") and never blocks publishing on it. Signing is
SigV4 (`lib/r2.js`, Node built-in crypto, no SDK).

## Migration

`node scripts/migrate.mjs` — fetches the live repo's manifest + every
`data/*.json`, and writes:

- `data/seed.json` — 1,077 rows (manifest total 1,077, 0 duplicates)
- `data/seed-meta.json` — dates/counts/`updated_at` (same numbers as manifest)

`node scripts/migrate.mjs --to-supabase` additionally uploads the seed to
Supabase (needs the env vars; run only after the SQL migration). The
`supabase/migrations/001_sports_articles.sql` schema file is committed in
this repo (the script does not regenerate it).

Seed normalisations: `image_url: ""` (3 rows) → `null`; the 9 self-hosted
images get `image_r2_key` under their original `assets/...` paths; design
images (from 2026-11-14) get `design/YYYYMM/<file>` keys. No slug renames
(all sports slugs are clean) and no caption scraping (sports pages have no
captions).

## Parity notes (checked against the live static site)

- **Homepage order is `published_at` DESC, not image-first.** The pipeline
  sorts each daily JSON image-first (rule 5C), but the live `app.js` re-sorts
  everything by `published_at` before rendering. The API defaults to the
  live order so the homepage matches; `?sort=image_first` returns the 5C
  order explicitly.
- **Search is better, not worse.** The live homepage only searches articles
  already loaded. The new API searches the whole corpus server-side. Same
  query box, wider results.
- **Meta count is the server total**, not the number of cards currently loaded.
- **Article pages** replicate the static template (same classes, same header,
  same language-switch script — now fetching `/api/article` instead of the
  daily JSON), with the sports no-hero rule for imageless articles.
  Share is one button, not a row of ten (2026-11-14, same as the news site):
  it opens a panel on mobile and desktop alike (2026-12-01, #168: mobile used
  to jump straight to the system share sheet, which hid the poster button —
  system share is now a button inside the panel, shown only when
  `navigator.share` exists). The panel has WhatsApp, Facebook, X, Telegram,
  Weibo (direct share URL) and WeChat (QR code — WeChat has no web share URL),
  plus copy link, plus a "🖼 分享海報" button that draws a 900×1240 canvas
  poster (Ktalk-style, owner decision): article cover on top (fetched through
  the same-origin `/r2/` path as a blob, so the canvas never taints — the R2
  host sends no CORS headers; the `/r2/` rewrite was added to `vercel.json`
  for this), full title in the middle in the current language (never
  truncated, bold), QR code of this article's own URL plus 「微信掃一掃睇全文」,
  site name at the bottom. No-cover articles get a brand-red block with the
  site logo on a white card, never blank, never an AI image. The poster is
  shown as an `<img>` with a long-press-to-save hint; desktop also gets a
  download button. Only the share labels follow the language switcher (the
  read-original button, footer and source name are still hardcoded Traditional
  on this site). The homepage list uses the same treatment: one ⤴ button per
  card, one shared panel for the whole list. All client-side (no new function
  — the app has 11).
  Every article page also declares a canonical link to its www.hksports.hk
  URL (2026-11-17): the same article is served from apex and www, and with no
  declared canonical Google picked the apex version — 21 www pages were listed
  as duplicates in Search Console. The homepage (`index.html`) declares the
  same for its own URL.
  Publish times are always Hong Kong time (2026-11-17, same as the news
  site): the list cards show the absolute time plus a relative time for the
  last 24 hours ("17/11 22:23 · 1 小時前"), the article page shows the full
  date with the timezone label ("2026年11月17日 22:23（香港時間）"), all in
  three languages; the relative time is computed in the browser and refreshed
  every minute, never baked into server HTML (the article page is cached 60s).
- **Sitemap/RSS** use the request host (staging host on staging,
  `hksports.hk` in production via `SITE_URL`), so compare slugs, not hosts.
  A Google News sitemap lives at `/news-sitemap.xml` (2026-11-17): the same
  function as the regular sitemap (`?news=1` via the vercel.json rewrite),
  only articles from the last 48 hours, with `<news:news>` (publication
  港體育, language zh-tw); submit it in Search Console under the
  www.hksports.hk property.
- **Ingest in seed mode returns 503** (after auth): there is no database to
  write to, and staging must not pretend an insert succeeded. The 401
  (wrong/missing secret) and 400 (bad body) paths are testable on staging; the
  insert→verify→delete test needs the Supabase project from the steps above.
- **Paging is server-side:** `/api/articles` fetches only the requested page
  from PostgREST (limit + offset, `Prefer: count=exact`, total from the
  Content-Range header). Tag + search are combined into one PostgREST `and`
  group, so both apply server-side. Date filters use the Hong Kong day window
  (the same day the `/api/meta` chips count). The homepage loads one page at
  a time: the Load More button fetches the next page, and scrolling it into
  view does the same automatically — the full 1,077 articles are never
  preloaded.

## Local test

```bash
node scripts/serve.mjs 3100   # http://localhost:3100 (seed mode, no env needed)
# With a test ingest secret (seed mode: auth works, insert returns 503):
INGEST_SECRET=test-secret node scripts/serve.mjs 3100
```

## Files

| Path | What it is |
|---|---|
| `index.html`, `assets/style.css`, `assets/logo-*.png`, `assets/favicon.png` | copied verbatim from the live repo |
| `assets/app.js` | live `app.js` with only the data loading changed (diff it: theme/i18n/render/share code is identical); SPORTS now has all 23 keys |
| `lib/data.js` | the data seam (seed ↔ Supabase, R2 ↔ stored image URLs) |
| `api/*.js` | Vercel serverless functions (no dependencies, no framework). 11 functions — shared code lives in root `lib/`, NOT under `api/`, or Vercel would count it as a function (Hobby limit is 12 per deployment) |
| `admin/index.html` | admin UI (Google SSO; calls `/api/admin/*`) |
| `lib/admin-auth.js` | shared Google SSO session check for all `/api/admin/` routes |
| `api/admin/config.js`, `api/admin/auth/callback.js` | admin sign-in: client-id config, ID-token exchange (logout is a branch of the callback — server-side cookie expiry) |
| `api/admin/articles.js` | admin article list / get / create / edit / delete |
| `data/seed.json`, `data/seed-meta.json` | migration snapshot (regenerate with `scripts/migrate.mjs`; empty until the seed phase) |
| `scripts/migrate.mjs`, `scripts/serve.mjs` | migration + local dev server |
| `supabase/migrations/001_sports_articles.sql` | DB schema + RLS + `sports_meta()` |
| `supabase/migrations/002_extra_images.sql` | adds `extra_images` jsonb to `sports_articles` (multi-photo articles) |
| `supabase/migrations/003_body.sql` | adds `body` jsonb to `sports_articles` (full article text) |
| `vercel.json` | rewrites `/a/:slug.html`, `/sitemap.xml`, `/rss.xml`; functions region `sin1` |

## 地點相鐵律：發生地點嘅圖一定要似返嗰個地方（2026-11-22 Eddie 指示）

新聞涉及具體發生地點（某條街、某座樓、某個屋苑、某個區）嗰陣，配圖唔可以憑空創作一個同實地差太遠嘅場景——本地讀者一眼就認得出唔似。次序：

1. **首選真實相**：嗰條路／嗰個位置本身，或者佢附近（政府新聞處、Wikimedia Commons CC、Unsplash／Pexels，註明出處；通訊社同版權黑名單照舊唔用）。
2. **搵唔到就用外貌相近嘅真實位置**：同區、樓宇類型同街道格局差唔多嘅地方，圖說要寫明係邊度，唔可以扮係事發現場。
3. **真係要用 AI 設計圖**：寫 prompt 之前先睇嗰個地點嘅真實相，將實地特徵寫入 prompt（街道闊窄、樓宇類型同高度、招牌、欄杆、山／海／天橋等背景、標誌性顏色）；生出嚟要同真實相對一次，唔似樣就重做或者唔用。照舊要有「AI設計圖片」標籤，唔可以扮真實新聞相。
4. 地點唔明確（冇講明邊度）先至用 SOP 嗰套去地域化通用背景。

唔肯定個地方係點樣就唔好估——寧缺勿錯。

## Sports cover images: real photo first, logo matchup cover as fallback (2026-11-23, owner's decision)

Order for every sports article image (set by the owner on 2026-11-23 03:11; it
replaces the earlier same-day "matchup cover first" wording):

1. **A real photo from the event itself.** Club, league or association
   official photos, Wikimedia Commons CC, or photos supplied by the owner. If
   one exists it is used and no logo cover is made.
2. **An older real file photo of the same kind**: the team in its kit, the
   venue, or a player headshot. It must show the right team, the right person
   and the right venue, be captioned 「資料圖片」 with its source, and never
   be passed off as a photo of this match.
3. **The logo matchup cover**, only when neither of the above exists: both
   teams' real logos with a big headline and big score.

Copyright rules are unchanged at every step. Every article needs its own
different design: no single template is repeated across articles, including
logo covers, so the homepage never becomes a row of identical covers.

When the fallback **matchup design cover** is used, it is composed with PIL,
not AI-generated:

- Built by the pipeline script `sports-test/matchup_cover.py` from both teams'
  verified real logos (logo library `sports-test/team-logos/<league>/`, with
  provenance in `sources.json`). A new logo must come from the club/league
  official site or Wikimedia Commons and be checked by eye as the club's
  current crest before it is added. If either logo cannot be verified, the
  article falls back to the AI design route. Crests are never drawn by AI, and
  third-party official matchup graphics are never reused.
- Layout: bright background with faint logo watermarks, competition name as
  text at the top, zh_hant team names above the logos, winner on the left,
  score under each logo, the article's own zh_hant title in two lines.
- Label on the image: 「設計圖片」 (not 「AI設計圖片」, since nothing is
  AI-generated). Caption: 「設計圖片：球隊標誌屬各球會所有。」
- JPEG under 200KB, uploaded under a new R2 key
  `design/YYYYMM/<id>-matchup.jpg`; `image_url`, `image_r2_key` and
  `image_caption` are ingested as usual.
- A context line (region/group) appears only if the article states it.
- Background colour and pattern vary from one article to the next.
- An official club photo (credited, no agency watermark) may be combined with
  the logos as a hybrid cover; the caption then also carries the photo credit.
- Matchup covers have no `image_prompt` and must not go through the admin
  batch `auto-submit`.
- Non-match stories that use the AI design route must not repeat the
  composition of the previous sports images: rotate stadium wide shot,
  equipment close-up, side-on action and backs. A lone ball at centre court or
  in the centre circle is banned as the default composition.

## Eyeball gate before any generated image goes live (owner's decision, 2026-11-23)

This replaces the 2026-11-12 "fully automatic, auto-approve, nobody looks" mode described elsewhere in this file.

Why: readers see the image before they read the text, so a wrong or unlike image misleads them about the whole story. An image may be assembled or composited, but everything in it must be real. An image should also carry emotional impact, not just fill a slot.

How it works (`POST /api/admin/batch`, `x-ingest-secret`):

- `auto-poll` now HOLDS finished images in R2 staging and does not publish them. Each batch result lists `pending_review: [{ id, article_slug, staging_url }]`. Only an explicit `{ "action": "auto-poll", "approve": true }` restores the old auto-approve behaviour; the pipeline does not use it.
- The pipeline downloads and looks at every `staging_url`, then calls `{ "action": "auto-approve", "itemIds": [...] }` for the good ones and `{ "action": "auto-reject", "itemIds": [...], "reason": "..." }` for the rest. Both work on items from auto batches only.
- Reject when the image has stray or garbled text, a white patch, an invented shop sign, logo or building sign, a scene that does not resemble the stated location, a wrong, duplicated or covered title, a missing or misplaced label, or cannot be brought under 200KB.
- A rejected image never goes live. The article stays published without an image until a fixed one is ready (real photo first; otherwise a text-free scene with the title composited by PIL).
- `auto-submit` no longer resubmits an article whose image was rejected at the gate. Fix it by hand or with a manual Generate in the admin.
- Failed items are still never approved, and the 3-attempt retry cap is unchanged.

## Article page meta line (owner decision, 2026-11-23)

- Same as the news app: the meta line under the cover shows only the sport tag
  and the publication time. The source name is no longer printed there; the
  "閱讀原文" button below still links to the source, and the source is still
  stored on every article.
- The sport tag shows the proper label (e.g. 足球, 賽車), not the raw key
  (`football`, `motorsport`), and follows the language switch (繁／简／EN).
  Labels come from `SPORT_LABELS` in `api/article-page.js`, kept in step with
  `SPORTS` in `assets/app.js`.

## Batch 重做圖片：auto-resubmit（2026-11-24）

驗圖唔過關嘅圖一律經 batch（半價）重做，唔直接正價生。做法：先 ingest 改好嘅 `image_prompt`（`image_url` 留空），再 POST `/api/admin/batch` `{ "action": "auto-resubmit", "slugs": [...] }`（`x-ingest-secret`）。每篇最多重做 1 次（已有 2 個 rejected 項目就拒絕，篇文維持無圖）。之後照常 `auto-poll` → 親眼驗 → `auto-approve`／`auto-reject`。代價係冇即時圖，要等下一輪。

## Share preview text is short (owner decision, 2026-11-24)

`og:description` now uses the same short teaser (~80 chars) as `twitter:description`, so WhatsApp / Facebook / X share previews show a few dozen characters plus the link, never a long chunk of the article. `<meta name="description">` keeps the 280-char excerpt for search engines. The article page itself still shows the full text.

- 2026-11-25：首頁／列表「分享」掣（手機系統分享）之前將成篇摘要當分享文字送出，WhatsApp 等會成篇貼出；已改為只送標題＋連結（`assets/app.js` openShare）。分享規矩：只可短 teaser＋link，絕對唔送全文。
- 2026-11-25：列表縮圖同文章頁主圖裁切位由置中改為 `object-position:center 25%`（直度相置中裁會 cut 走主角個頭）。

## 最新出文報告頁 `/report`（2026-12-01，Eddie 批准，Issue #181）

取代每兩個鐘一次嘅 WhatsApp 新文通知：Eddie 自己開 link 睇。

- 位置：`report/index.html`，固定網址 `https://www.hksports.hk/report`（Vercel 目錄索引；新聞站同一網址結構，`https://www.hkcnexpress.com/report`）。
- 開頁即時讀 `/api/articles?limit=100&page=1` + `page=2`（fetch `cache: "no-store"`），按 `published_at` 由新到舊，列出最近 48 小時出文；唔夠 100 篇就列最近 100 篇。
- 每日一組：組頭顯示當日總篇數。每行：出文時間（香港時間，`Asia/Hong_Kong`）、繁體標題（連結去 `/a/<id>.html`）、分類（`assets/app.js` 嘅 `SPORTS`，文章用 `sport` 欄位）、有冇封面圖（`image_url` 有冇值）。
- 手機版：窄屏時表格變直排卡片（時間／分類／有圖徽章一行，標題一行）。
- 唔公開收錄：`<meta name="robots" content="noindex, nofollow">`，sitemap 係由文章表即時生成（`api/sitemap.xml.js`），靜態頁唔會入去；首頁冇加連結。
- 冇改任何現有頁面同 API。

## Google 收錄修正（2026-12-01，江仔批准，Issue #180）

Search Console 實數（報表更新至 11-27）：體育站收錄 8／未收 1,120，其中 21 頁「重複網頁；使用者未選取標準網頁」；11-13 至 11-29 Google 只爬咗 11 次，sitemap 自 11-14 冇再讀。

- 地址合一（最優先）：apex `hksports.hk` 全部路徑 308 轉去 `https://www.hksports.hk/` 同一路徑（Vercel domain 設定，唔係 code；同新聞站 hkcnexpress.com → www 一樣）。sitemap、news-sitemap、rss、og:url、分享連結、分享海報二維碼一律出 www 網址（`api/article-page.js` `CANONICAL_BASE = https://www.hksports.hk`；`lib/data.js` fallback 改 www；分享 QR／連結用 `location.href`／`location.origin`，頁面本身 serve 喺 www，QR 自然係 www）。
- 首頁伺服器直出最新文章清單：`vercel.json` 將 `/` rewrite 去 `api/article-page?home=1`，`api/article-page.js` 嘅 `HOME_SHELL`（同舊 `index.html` 一模一樣）只係 `#cards` 預先填好最新 30 篇真 `<a href="/a/...">` 連結；`assets/app.js` 載入後照常 render，版面外觀不變，curl／Google 唔跑 JS 都數到連結。`index.html` 已刪除——靜態檔喺 `/` 會蓋過 rewrite（上線驗過：`/` 原樣回靜態殼，0 條連結）；`/index.html` 308 去 `/`。DB 攞唔到文會出空殼等 `app.js` 補 render，唔會 500。
- 文章頁加「相關文章／最新文章」5–8 條真連結（同分類優先，唔夠用最新文章補；`api/article-page.js` `getRelated`）。
- 文章頁加 NewsArticle JSON-LD（`api/article-page.js` `jsonLd`）：headline、datePublished／dateModified（香港時間 `+08:00`；表冇 `updated_at`，dateModified 用 publish time，唔作資料）、image（封面絕對網址，冇圖唔出）、publisher（港體育）、mainEntityOfPage（canonical 網址）、inLanguage `zh-Hant`；唔寫作者人名。
- `robots.txt` 補兩行 `Sitemap:`（`https://www.hksports.hk/sitemap.xml` 同 `news-sitemap.xml`）；原有 content-signals 內容保留。新聞站嗰邊同一輪新增 `robots.txt`（Allow /、Disallow /api/、兩個 Sitemap）。
- HEAD 支援：文章頁同首頁 HEAD 回 200（只回 headers；`curl -I` 驗收用），唔再 405；GET 行為不變。
