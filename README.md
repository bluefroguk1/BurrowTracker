# BurrowTracker

A filterable list of every **Burrows & Badgers** miniature in the
[Oathsworn Miniatures store](https://www.oathswornminiatures.co.uk/c/4553237/1/burrows-badgers.html),
showing faction, species, size, image, price (inc. VAT), stock level and a link to each model.

A second tab, **Rules, Starter Bands & Accessories**, covers the *Game Rules & Starter Bands* and
*Supplements & Accessories* store categories. Each starter band lists what's in the box, read from its
store page; any item that's also sold on its own links to that model.

Live page: **https://bluefroguk1.github.io/BurrowTracker/**

## How it works

| Piece | File |
|---|---|
| Scraper (Python) | `scraper/scrape.py` |
| Schedule + manual trigger + deploy | `.github/workflows/poll.yml` |
| Web page (GitHub Pages) | `docs/index.html` |
| Data (written by the scraper) | `docs/data/models.json` |

* **Automatic poll:** every day at 18:30 UK time (on Fridays that's just after the store's 6pm restock).
  A backup run at 20:30 only polls if the first one didn't happen. GitHub can start scheduled runs
  many hours late; a run that starts after midnight still counts as the previous evening's poll.
* **Manual poll (repo owner only):** Actions → *Poll Oathsworn store* → **Run workflow**. It always runs.
  The page has no poll button, so visitors can't start polls.
* **New models:** a model gets a **New** badge and goes to the top of the table if it first
  appeared after the previous Friday poll. It keeps the badge until the following Friday's poll, so New
  covers a week even though the store is checked daily.
  Models restocked from zero get a **Back in stock** badge on the same basis.
* **Stock:** read from the store's listing pages. 0 = Out of stock, 1–3 = Low stock, otherwise In stock.
* **Removed models** stay in the data as "No longer listed". They're hidden by default; untick the box to show them.
* **Safety check:** if a store page comes back empty, or a poll finds fewer than half the models seen
  last time (site down or layout changed), the data is left unchanged and the run is marked as failed.

### Being polite to the store

* About 22 requests per poll (robots.txt, ~21 category pages, plus starter band pages only when needed), one per second.
  That's once a day, plus any manual polls you run.
* Only uses URLs the store's `robots.txt` allows. It reads robots.txt at the start of every poll and refuses
  any URL it disallows, so it follows the store's rules if they change.
* Never opens individual product pages for stock or price; the category pages carry both.
  A starter band's contents are re-read only when the band is new, its price changes, or the cached copy is 4 weeks old.
* If the store answers "too many requests" or "unavailable" (HTTP 429/503), the poll stops at once and changes nothing.
* Identifies itself in every request with a link to this repo, so the store owner can see what it is and get in touch.

## One-time setup

1. Upload these files to the repo, keeping the folder structure, including `.github/workflows/poll.yml`.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. **Settings → Actions → General → Workflow permissions: Read and write permissions** → Save.
4. **Actions** tab → enable workflows if asked → *Poll Oathsworn store* → **Run workflow**.
   This first run takes a baseline snapshot, so nothing is marked New yet.
   The page is live a minute or two later.

## Tweaking

* Store categories scraped: `CATEGORIES` in `scraper/scrape.py` (each one goes to the "models" or "extras" tab).
  When you add a category, its existing items count as the baseline, so they aren't all marked New.
* Factions: only the ten rulebook Allegiances (`VALID_FACTIONS` in `scraper/scrape.py`); `FACTIONS` maps store tags onto them.
  Species: `SPECIES` lists the known ones; add new animals there.
  Every other store tag (City Watch, Pirates, Rare Beast…) goes in the Tags column (`NON_SPECIES` tidies their names).
* Catalogue codes (BB01…): `docs/data/catalogue_codes.json` maps store product IDs to codes from the
  [February 2025 catalogue](https://burrowsandbadgers.com/downloads/burrows&badgers-catalogue-february2025.pdf).
  New store products have no code until you add them there. Where the catalogue repeats a name
  (e.g. three "Mouse Knight" codes), codes were assigned in the order the store added the products.
* Low-stock threshold: `LOW_STOCK` in `scraper/scrape.py`.
* Tests: `pip install -r scraper/requirements.txt && python -m unittest discover -s scraper/tests`
