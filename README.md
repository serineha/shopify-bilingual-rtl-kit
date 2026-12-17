# Shopify Bilingual & RTL Kit 🇸🇦 / 🇬🇧

Drop-in Liquid snippets and CSS for **Arabic + English Shopify stores** — built from real fixes on production stores that sell in several markets.

![cover](docs/cover.png)

## The problems this kit solves

| Problem in a bilingual store | Fix in this kit |
|---|---|
| A product or collection exists only for one market, but the menu shows it in every language | `locale-nav.liquid` hides links per language from a theme setting, no duplicate menus |
| Footer titles typed in the editor stay Arabic on the English storefront | `footer-columns.liquid` takes titles from locale files, with an editor override |
| Admin URL redirects do nothing because the page still exists (page builders) | `locale-redirect.liquid` redirects from the theme, globally or for one language |
| Arrows point the wrong way, prices and phone numbers break in RTL | `rtl-kit.css` with logical properties, icon flipping and LTR islands |
| The language switcher shows codes (`ar`, `en`) instead of names | `language-switcher.liquid` shows العربية / English and stays on the same page |

## Install

1. Copy `snippets/`, `assets/rtl-kit.css` and merge `locales/*.json` into your theme.
2. Add the settings block from [`docs/settings_schema.snippet.json`](docs/settings_schema.snippet.json) to `config/settings_schema.json`.
3. In `layout/theme.liquid`:

```liquid
<head>
  {% render 'locale-redirect' %}
  {{ 'rtl-kit.css' | asset_url | stylesheet_tag }}
  ...
</head>
<html lang="{{ request.locale.iso_code }}" dir="{% if request.locale.iso_code == 'ar' %}rtl{% else %}ltr{% endif %}">
```

4. Use the snippets where you need them:

```liquid
{% render 'locale-nav', menu: section.settings.menu %}
{% render 'language-switcher' %}
{% render 'footer-columns', blocks: section.blocks %}
```

## Example settings

```
Hide in English:   school-pack-70, ramadan-only
Redirect rules:    /pages/packages -> /collections/packages
                   en:/pages/eid-offers -> /collections/all
```

## Safe workflow I follow on client stores

- Work on a **duplicate, unpublished theme**, never the live one.
- Push only the changed files: `shopify theme push --theme <id> --only snippets/locale-nav.liquid --nodelete`
- Share a preview link (`?preview_theme_id=<id>`) and publish only after the client approves.

## Tech

Liquid · Shopify Online Store 2.0 · CSS logical properties · Shopify CLI

---
Made by **Serine** — Shopify & full-stack developer.
