# Admin setup — XML Feed mode

Configuration in [app.find-iq.com](https://app.find-iq.com) for shops that feed data via XML (no CMS module).

## 1. General settings

**Smart Search → Settings → General settings:**

- **Connection type:** `XML Feed`
- **Currency:** choose symbol (`₴`, `$`, `€`) and position (before/after the price)
- **Languages:** enable every language your shop serves; feeds and search results are scoped to these

Save the General settings **before** pointing to a feed.

## 2. Point Find-iQ at the feed URL

**Smart Search → Settings → Import:**

1. Paste your public feed URL, e.g. `https://your-shop.com/findiq/feed.xml`
2. Click **Save and validate**
3. Find-iQ fetches the file once and reports:

| Status | Meaning |
|---|---|
| `Ready` | URL is reachable, well-formed XML, parsing passed |
| `Active & Synced (N items processed)` | Indexing has started / completed |
| `Connection error` | URL unreachable, wrong content type or malformed XML |

If there are errors, the panel surfaces the offending line / missing field. Fix the feed and click Save again.

## 3. Search template

**Smart Search → Search template:**

- **Selector class** — CSS selector of your search input (e.g. `#search-form input`, `.site-search`, `#header-search, #mobile-search-btn`)
- **Design** — pick from Design 1 / 2 / 3 presets
- **Colours & Branding** — background, text, accent, border
- **Animation phrases** — toggle "Use custom phrases" and add your own, or leave off to let Find-iQ auto-generate from the catalogue
- **Custom CSS** — any extra tweaks

Right of the form is the live preview. Save when done.

## 4. Optional tuning

| Page | Why |
|---|---|
| **Synonyms** | Manual one-way / two-way synonyms — rescue queries that don't match product text |
| **Stop words** | Ignore common noise words in your language |
| **Stickers** | Attach "Sale", "New", "Bestseller" badges driven by thresholds (sales count, days active, etc.) |
| **Settings → Index fields** | Toggle which product fields participate in full-text search (Name is always on) |

## 5. Verify search works

1. Install the widget script on your site (see [widget-manual-install.md](widget-manual-install.md))
2. Reload the site, type a query into your search input
3. You should see Find-iQ suggestions and results appear
4. **Smart Search → Analytics → Overview** starts collecting data — check back after a few minutes

## Recommended feed refresh cadence

- **Hourly** for stock and prices if your inventory changes fast
- **Daily** for full catalogue refresh (names, descriptions, images)
- Find-iQ will re-fetch the URL on the interval you choose during import setup
