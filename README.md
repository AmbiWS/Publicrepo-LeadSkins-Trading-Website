# Steam CS:GO Trading Website Frontend Template

> [!IMPORTANT]
> **This is a public partial version of the project.**
> About half of the source files — including **all page markup, all styles, UI graphics, the item-rendering backend and the item database** — are intentionally **not included**.
> The repository does **not** run as-is and is published only to present the project. The full source is kept private.
>
> 💬 **Interested in the full version?** Contact me on Telegram: [@ambiexc](https://t.me/ambiexc)

### About  

Developed in 2020.  
This is a common frontend template of website for trading between Steam community.  
Project developed from scratch for the purpose of familiarizing Web developing.  
Bugs may occur, requires some fixes for commertial use.  

Tools: HTTP, CSS, JS, jQuery, Bootstrap, NoUiSlider, PHP, MySQL.  

Specifically current project represents main page for trading, and including:  
* Trading page design
* Static json file with CS:GO items as example (parsed from loot.farm website)
* Parsing and drawing items from json file
* Filters to find or sort items you looking for
* Three different currencies
* Dynamic pseudo-online script
* Observing and recording viewers count through the MySQL database

---  

### Snapshot

![Snapshot](snapshot/snapshot2.png)

---

### Public partial version

**Included:** `.htaccess`, `src/stat.php`, `src/js/` — `sit.js`, `iex.js`, `stf.js`, `sli.js`, `rsb.js`, `rst.js`, `ftr.js`, `srl.js`, `tgl.js`, third-party `src/js/nouislider/`, screenshots.

**Not included:**

| Part | Files |
|---|---|
| Page markup | `index.php`, `src/header.php`, `src/jumbotron.php`, `src/maincontainer.php`, `src/footer.php` |
| Styles | `styles/styles.css` |
| Item parsing, drawing and sorting | `src/items.php` |
| Trade window and item-card scripts | `src/js/cld.js`, `src/js/idr.js`, `src/js/flt.js`, `src/js/clp.js` |
| UI graphics | `src/img/` |
| Items database | `src/730.json` |

---

### Full version

If you are interested in the full version of this project, contact me on Telegram: [@ambiexc](https://t.me/ambiexc)
