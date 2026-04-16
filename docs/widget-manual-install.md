# Installing the widget manually

Without a CMS module nothing adds the widget script automatically — you do it once in your site template.

## 1. Get the URLs

In the Find-iQ admin panel: **Smart Search → Search template** — at the top of the page you will see:

- **CSS URL** — something like `https://find-iq.com/bundles/.../style.css`
- **JavaScript URL** — something like `https://find-iq.com/bundles/.../search-widget.js`

These are generated per shop and baked with your selector / design choices. Copy both.

## 2. Embed in your site template

Add the two tags to your site header, ideally just before `</head>`:

```html
<link rel="stylesheet" href="https://find-iq.com/bundles/.../style.css">
<script src="https://find-iq.com/bundles/.../search-widget.js" defer></script>
```

The `defer` attribute lets the page render first and the widget initialise once the HTML is parsed.

### Cache busting

Append a timestamp-like query parameter when you redeploy the shop, so browsers don't serve the old bundle:

```html
<link rel="stylesheet" href="https://find-iq.com/bundles/.../style.css?v=20260416">
<script src="https://find-iq.com/bundles/.../search-widget.js?v=20260416" defer></script>
```

Find-iQ's native CDN already handles versioning, but the query parameter helps when proxies or CDNs in front of your shop cache assets aggressively.

## 3. Selector tip

The JavaScript bundle attaches the widget to the CSS selector you set on **Search template → Selector class**. Double-check that the selector matches the real DOM of your site — open DevTools, inspect your search input, look for a stable `id` or class and paste it into the admin. Multiple selectors can be comma-separated:

```
#header-search, #mobile-search-btn, .search-field
```

## 4. Verify

Reload the storefront, open DevTools → Network tab, filter by "find-iq":

- Both CSS and JS should load with HTTP 200
- Typing in the search input should trigger a request to the Find-iQ search API

If the widget does not appear, open Console and look for `find-iq` related errors. The most common cause is a wrong selector — check it in the admin.

## 5. Updating the widget

Changes in Find-iQ admin (colours, selector, design preset) rebuild the CSS / JS bundles automatically. The URLs stay the same — next time a visitor opens your site with a cold browser cache, the new version loads.

If you want to force-refresh, bump the `?v=` query parameter when you redeploy the site template.

## Removing the widget

Just delete the two `<link>` and `<script>` tags from your template.

## See also

- [XML feed format](xml-feed-format.md)
- [Admin setup](admin-setup.md)
