# Static landing pages — SEO and LLM exposure

Playbook for Remilia **static GitHub Pages** sites: one host, one (or a handful of) crawlable HTML documents, no SPA, no MediaWiki.

Reference implementation: `https://miladycraft.net/` (`remiliacorp/miladycraft.net`), checked live 2026-08-21. Next apply: `https://miladymaker.net/` (`remiliacorp/miladymaker`).

Sibling specs (different corpus, do not copy blindly):

- Wiki encyclopedia: `wiki/docs/seo-llm-exposure-spec.md` (`wiki.remilia.org`)
- Logged-in network: `reminet/docs/seo-llm-exposure-spec.md` (`www.remilia.net`)

This document is the static-host slice. Search and models should learn **what the product is**, unfurl **one honest card**, and be sent to the wiki for facts. They should not be invited to index gifs, OST, zips, or operator notes.

Live path: GitHub Pages + custom domain (`CNAME`). There is no crawler-UA fork. The HTML in git **is** the ranking document.

---

## Philosophy

Two audiences, same hygiene.

**Search engines** should rank a handful of durable URLs:

- The product homepage (`https://{host}/`), with a real name, description, image, language, and canonical.
- Optional public documents already linked from the page (PDF white paper). Not decorative binaries.

They need HTML a crawler can read **without executing JavaScript**. That is already true if the site is static. Do not introduce a SPA shell.

**Language models** asked “what is {product}?” will fetch `/llms.txt` if it exists, then the homepage. They need:

- `llms.txt` that says what this host is, lists the public URLs, and **points at the wiki article** for encyclopedia facts.
- `llms-full.txt` on a one-page site is a short inventory plus “cite elsewhere,” not a scrape of every asset.
- Robots that allow those reads. Training opt-out is a product decision; miladycraft **allows** GPTBot / ClaudeBot / PerplexityBot / Google-Extended / Applebot-Extended because this is a public landing page, not a member dump.
- The same canonical host humans use (`https://{host}/`).

SEO and LLM exposure here are: one host, one description string, crawler files that are files, cite the wiki. They are **not** “index every file GitHub Pages can serve.”

What this playbook does **not** optimize for:

- **SPA / OpenGraph SSR.** There is no React shell. Do not add one for crawlers.
- **Sitemap of gifs, OST, favicons, or pack zips.** Those are not documents.
- **`llms-full.txt` of every image.** Models should not treat `banner.png` as an article.
- **`keywords` meta for ranking.** Google ignores it. Harmless if already present; do not design around it.
- **`Sitemap:` pointing at `llms.txt`.** Robots `Sitemap:` is XML only. `llms.txt` is fetched at the well-known path.

---

## Origin audit (do this first)

Fetch with a normal UA. GitHub Pages has no bot rewrite.

| Request | Must be | Fail if |
|---|---|---|
| `GET /robots.txt` | 200 `text/plain` | 404 GitHub Pages HTML (`Page not found · GitHub Pages`) |
| `GET /llms.txt` | 200 `text/plain` | same 404 HTML |
| `GET /llms-full.txt` | 200 `text/plain` (optional but cheap on a landing) | 404 HTML |
| `GET /sitemap.xml` | 200 XML (`application/xml` or `text/xml`) | 404 HTML |
| `GET /` | 200 `text/html` | SPA shell, empty body |
| `GET {og:image URL}` | 200, magic bytes match `Content-Type` | HTTP URL on an HTTPS page; `.png` that is `GIF89a` |

Also record:

- `<html lang>` present?
- Duplicate `<title>` / `meta name="description"` / `og:image`?
- `meta name="keyword"` (singular — invalid) vs `keywords`?
- Canonical + `og:url` + `twitter:url` agree, HTTPS, trailing slash on the homepage?
- `og:image` / `twitter:image` HTTPS?
- JSON-LD present? Does it **quote the same description** as the meta tag?
- Heading outline: exactly one `<h1>` naming the product? CSS for `h1` matching the old `h2` chrome if you only restyle the tag?
- Valid HTML around CTAs (`<a>` not nested in `<button>` with crossed tags).
- Head links that 404 (`mask-icon` SVG, apple-touch, etc.).
- Visible link to `https://wiki.remilia.org/{Article}`?

miladycraft before the pass: robots / llms / sitemap were all Pages 404 HTML; OG image was `http://` and a GIF named `.png`; two conflicting descriptions; no `lang`, canonical, JSON-LD, or H1.

---

## Copy contract (one string)

Pick **one title** and **one description**. Use them everywhere. Divergence is how models and Google disagree.

| Slot | Rule | miladycraft |
|---|---|---|
| `<title>`, `og:title`, `twitter:title` | Brand + what it is. Not brand-only if the query is “minecraft modpack.” | `Miladycraft - Minecraft Metaverse Modpack` |
| `meta name="description"`, `og:description`, `twitter:description`, JSON-LD `description`, `llms.txt` lead | Same sentence. Product, owner, one distinctive fact. | Remilia's Minecraft metaverse modpack and official SMP: a social environment with proximity voicechat, developed by and for Milady. |
| Visible `<h1>` | Product name (can be shorter than `<title>`). | `Miladycraft Metaverse` |
| Visible first `<p>` | May be longer lore. Must not **contradict** the meta sentence. | proto-metaverse / proximity voicechat paragraph |

Do not leave an old “Primary Meta Tags” block next to a new one. One `<title>`. One description meta. Drop `meta name="title"` (the title element is enough).

---

## Discovery files

Commit them at the **site root** (GitHub Pages serves the repo root). Exact `handle` is free: there is no SPA `try_files`.

### `robots.txt`

```
# https://{host}/ — public landing page. Search and answer engines are welcome.
User-agent: *
Allow: /

User-agent: GPTBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: Applebot-Extended
Allow: /

Sitemap: https://{host}/sitemap.xml
```

- Named allow stanzas record the AI-crawler policy. Do not rely on `User-agent: *` alone if product wants an auditable allow.
- **Do not** add `Sitemap: https://{host}/llms.txt`. Invalid.
- If this host later grows private paths, `Disallow` those. A landing page has none.
- Add the `Sitemap:` line only when `sitemap.xml` exists (or land both in one commit). miladycraft shipped robots first without it, then forgot to add the line — do not repeat.

### `sitemap.xml`

Only crawlable **documents**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://{host}/</loc>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <!-- optional: PDF / extra HTML already linked from the homepage -->
</urlset>
```

HTTPS. No gifs, audio, favicons, CSS. Extra HTML pages (FAQ, mint, traits) go in **if** they are public, unique, and linked.

### `llms.txt`

Curated map. Lead quote = the description contract. Then:

- What this host is (static landing, not the encyclopedia).
- Docs: homepage, on-host PDFs, **wiki article URL**.
- Optional: download / Discord / Twitter / remilia.org / remilia.net / miladymaker.net as they apply.
- “Do not treat decorative binaries as articles.”

### `llms-full.txt`

On a one-page site this is still worth it: titles + one-liners so a model does not scrape HTML for the map. Sections:

- **On this host** — homepage, PDF, robots, llms, sitemap.
- **Cite elsewhere** — wiki article, wiki home, org site, sibling products, Discord, X.
- Explicit do-not-index list for OST/gifs/banners.

Do not append every new PNG.

---

## HTML head

Minimum:

```html
<html lang="en">
<meta charset="utf-8" />
<title>{Title}</title>
<meta name="viewport" content="width=device-width,initial-scale=1.0" />
<meta name="description" content="{Description}" />
<link rel="canonical" href="https://{host}/" />
```

Open Graph:

- `og:type` `website`
- `og:locale` `en_US` (unless the page is actually ja/ko)
- `og:url` = canonical (HTTPS, trailing slash on `/`)
- `og:site_name` = product
- `og:title` / `og:description` = copy contract
- `og:image` HTTPS, real still PNG/JPEG (not a mislabeled GIF)
- `og:image:type`, `og:image:width`, `og:image:height`, `og:image:alt`

Twitter:

- Use `name="twitter:*"` (not only `property=`). Parsers disagree; `name` is the original convention.
- `twitter:card` `summary_large_image`
- `twitter:site` the real handle (`@MiladyMaker333` / `@remiliacorp333` as appropriate)
- Same title, description, HTTPS image, `twitter:image:alt`

Favicons:

- Real MIME types (`image/png`, `image/x-icon` / `image/vnd.microsoft.icon`). Never `image/icon type`.
- Do not `<link>` a `mask-icon` / apple-touch file that is not in the repo (miladycraft `safari-pinned-tab.svg` 404).

`og:image` file:

- Magic bytes must match `Content-Type` and extension.
- Prefer a still ≥1200px wide. Body decoration can stay an animated GIF with `alt`.

---

## JSON-LD

One `<script type="application/ld+json">` graph. Types that match a **product landing**:

- `WebSite` — `@id` `https://{host}/#website`, `url`, `name`, `description` (copy contract), `publisher`
- `WebPage` — `@id` `https://{host}/#webpage`, `isPartOf` the site, `about` the product, `primaryImageOfPage` = OG image with width/height
- Product type — `VideoGame` / `SoftwareApplication` / `CreativeWork` as honest. miladycraft used `VideoGame` + `gamePlatform: Minecraft Java Edition` + `downloadUrl`. miladymaker is an NFT collection: `CreativeWork` or a collection type **without invented ratings, floor price, or supply** unless the page states them.
- `Organization` — Remilia Collective, `@id` `https://remilia.org/#organization`, `sameAs` wiki + official X + sibling hosts that are real.

`sameAs` on the product node: the wiki article (`https://wiki.remilia.org/Milady_Maker` or `/Miladycraft`).

Escape JSON. No fields the visible page does not support.

---

## Body HTML (crawler-visible)

- Exactly one `<h1>` naming the product. Other sections `<h2>`.
- If CSS only targeted `h2` (miladycraft title bar), **add `h1` to that rule**. Semantic tag change must not blow out layout (`font-size` / margins from user-agent stylesheet).
- Meaningful `alt` on the banner and any gif that is not purely decorative.
- Primary CTA is a single valid `<a>`. Do not wrap `<button>` in `<a>` or close tags out of order. If you restyle a former `<button>` as a link, restore **border and margin** the UA stylesheet used to provide.
- Visible wiki cite next to the other “docs” links (white paper \| Remilia Wiki: {Name}).
- `target="_blank"` → `rel="noopener noreferrer"`. `target="blank"` is invalid.
- Strip empty `<p>`, commented-out dead links, leftover mint widgets that 404.
- Typos in install/lore copy are ranking text. Fix them.

---

## Entity graph (Remilia properties)

Each static landing should name, in body + `llms.txt` + JSON-LD `sameAs`:

| Property | Role |
|---|---|
| `https://wiki.remilia.org/{Article}` | Encyclopedia (citable) |
| `https://remilia.org/` | Collective / org |
| `https://www.remilia.net/` | Network (only if the page actually uses it — downloads, profiles) |
| Sibling product hosts | miladymaker.net, miladycraft.net, etc. |
| Discord / X | Already on the page |

Do not wait on reciprocal links to ship this host. Reciprocals are **other repos** (wiki Main Page, remilia.org footer). File those separately.

---

## CSS / chrome regressions (miladycraft lessons)

Changing tags for SEO without CSS is a visual bug:

1. `h2` → `h1` inside `.m_box_bar` without `h1` in the heading rule → huge default H1, bar looks broken, box border “gone.”
2. `<button class="connect-button">` → `<a class="connect-button">` → lose UA button border/padding/margin unless the class defines `border`, `display`, `margin`, `text-decoration`.

Check the rendered chrome after every semantic HTML change. GitHub Pages has no preview app — look at `index.css` selectors, not just the HTML.

---

## Atomic issue split (how miladycraft was filed)

Independent PRs merge cleanly **except** every `index.html` head/body change. File atomic GitHub issues, implement in parallel, **rebase-and-squash `index.html` PRs one at a time**.

Discovery (no HTML conflict):

1. `robots.txt` (omit Sitemap until the XML exists, or land both together)
2. `llms.txt`
3. `sitemap.xml` (then add `Sitemap:` to robots if omitted)
4. `llms-full.txt`

Head / unfurl:

5. Deduplicate title/description
6. `keyword` → `keywords` or remove
7. `lang` + canonical + `og:site_name`
8. HTTPS `og:image` / `twitter:image`
9. Image bytes vs MIME vs extension
10. Favicon MIME / dead `mask-icon`
11. JSON-LD (same description string)

Body:

12. Single H1 **plus CSS** so chrome matches
13. Valid download/CTA markup **plus CSS** if the control type changes
14. Typos
15. Wiki link in the docs row
16. Unify copy contract across meta / OG / JSON-LD / llms (do this once, late, so you do not fight earlier PRs)

---

## Acceptance (curl)

```bash
HOST=https://example.net   # miladycraft.net / miladymaker.net

curl -sI "$HOST/robots.txt"   # 200, text/plain, not Pages 404
curl -sI "$HOST/llms.txt"
curl -sI "$HOST/llms-full.txt"
curl -sI "$HOST/sitemap.xml"  # XML

curl -s "$HOST/" | grep -E '<title>|<html lang|rel="canonical"|application/ld\+json|og:image|twitter:card|<h1'
# title, description, og:*, twitter name=, JSON-LD description: one string
# og:image: https, file(1) / magic bytes match Content-Type

curl -s "$HOST/robots.txt" | grep '^Sitemap:'
# exactly the XML sitemap
```

Visual: H1 in the title bar matches sibling H2 bars; primary CTA still has a 1px border and spacing.

Search Console: submit `https://{host}/sitemap.xml` once (not automatable from git).

---

## Apply next: miladymaker.net

Repo: `https://github.com/remiliacorp/miladymaker`. Host: `https://miladymaker.net/`.

Run the origin audit table first. Expected wiki cite: `https://wiki.remilia.org/Milady_Maker`. Org: Remilia Collective / remilia.org. Twitter: `@MiladyMaker333` unless the live page says otherwise.

Copy contract will differ (generative PFP collection, not a Minecraft pack). Do not reuse the miladycraft description. Reuse the **slots**.

JSON-LD product type: not `VideoGame`. No fake `offers` / `aggregateRating`.

If the mint UI or extra HTML pages are public and unique, they may belong in the sitemap; if they are dead or wallet-only, they do not.

This playbook file is operator documentation. Do not add `docs/` to the public sitemap.
