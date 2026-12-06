<div align="center">

# LeadSkins — Steam CS:GO Trading Website

**Frontend for a Steam skin-trading platform · 2020**

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_4-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

</div>

> [!IMPORTANT]
> **This is a partial, showcase-only version of the project.**
> About half of the source files — including **all page markup, all styles, UI graphics, the item-rendering backend and the item database** — are intentionally **not published**.
> The repository does **not** run as-is and is meant only to present the project. The full source is kept private.

---

## About

LeadSkins is a trading page for exchanging CS:GO skins between Steam users and the site's trade bots, built from scratch in 2020.

**Features**

- Two-sided trade window: your inventory ↔ bots' inventory, live offer totals and balance
- Item cards with wear (FN/MW/FT…), StatTrak™, stickers and trade-lock indicators
- Search, price range slider, sorting by price / float, StatTrak™ / sticker / bot-lock filters
- Three currencies (USD, EUR, RUB) remembered via cookies
- Lazy loading of items while scrolling
- Live site statistics (trades, users, online) stored in MySQL

## Screenshot

![LeadSkins trade page](snapshot/snapshot2.png)

<details>
<summary>More screenshots</summary>

![LeadSkins](snapshot/snapshot.png)

</details>

## What is published

| Path | Description |
|---|---|
| `.htaccess` | Clean URLs (rewrites `/page` → `page.php`) |
| `src/stat.php` | MySQL statistics endpoint (DB credentials are placeholders) |
| `src/js/sit.js` | Sorting requests |
| `src/js/iex.js` | Lazy loading on scroll |
| `src/js/stf.js` | Live statistics updater |
| `src/js/sli.js` | Price range slider setup |
| `src/js/rsb.js`, `rst.js` | Inventory refresh / reset requests |
| `src/js/ftr.js`, `srl.js`, `tgl.js` | Small layout and UI helpers |
| `src/js/nouislider/` | Third-party [noUiSlider](https://refreshless.com/nouislider/) library |
| `snapshot/` | Screenshots |

## What is not published

| Part | Files |
|---|---|
| Page markup | `index.php`, `src/header.php`, `src/jumbotron.php`, `src/maincontainer.php`, `src/footer.php` |
| Styles | `styles/styles.css` |
| Item backend (parsing, rendering, sorting, filtering) | `src/items.php` |
| Trade-window and item-card scripts | `src/js/cld.js`, `src/js/idr.js`, `src/js/flt.js`, `src/js/clp.js` |
| UI graphics | `src/img/` |
| Item database | `src/730.json` |

## Contact

For access to the full source or questions about the project — reach out via my [GitHub profile](https://github.com/AmbiWS).
