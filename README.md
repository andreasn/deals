# Wallet Discounts

A single-page, searchable list of member and customer discounts from:

- Hyresgästföreningen
- Naturskyddsföreningen
- Coop
- ICA (Stammis)
- Unionen
- Swedbank
- Trygg-Hansa

It is set up for Göteborg, so offers that only work in other cities are left out.

## Viewing it

Open `index.html` in a browser. It is one self-contained file. Only the Google Fonts load from the web.

To host it, turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch, root folder).

## What the page does

- Tap a membership card to show or hide its offers.
- Filter by category, or search by shop, place or need. Search ignores å, ä and ö, so "tag" finds "tåg".
- When a partner is offered through more than one card, it appears as one entry with a row per card. The best option is marked when there is a clear winner.
- Each offer has a source link and a label:
  - **Official page:** found on the organisation's own website.
  - **Check before use:** found on a local branch, an older newsletter or a third-party site.
  - **Ended:** no longer valid. Ended offers are hidden unless "Show ended offers" is ticked.

## Updating the offers

All offers are in the `OFFERS` array in the `<script>` near the bottom of `index.html`. Each entry looks like this:

```js
{org:"coop", partner:"Stena Line", fig:"up to 25 %", cat:"travel", group:"stena",
 desc:"…", how:"…", status:"official", url:"…", tags:"färja ferry …"}
```

- `org` is one of `hgf`, `nsf`, `coop`, `ica`, `uni`, `swb` or `th`.
- `cat` is one of the categories in `CATS`.
- `group` (optional) merges offers for the same partner. Merged groups are defined in `GROUPS`.
- `status` is `official`, `reported` or `ended`.
- `needs` (optional) names the card or package the offer requires.

Offers were last checked on 8 December 2026. They change often, so check the partner's terms before you buy.
