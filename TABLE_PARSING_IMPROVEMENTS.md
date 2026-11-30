# Handling every Davpack table layout

This note explains why `db/boxes_db.json` doesn't match the website, and how to change the parser so it works on every Davpack product table, not just one layout. It describes the plan only. No code has been changed yet.

## 1. Why the database doesn't match

### The class names are slots, not meanings

`parse_from_table` (`functions.py:47`) assumes each CSS class always holds the same kind of data:

| Class | What the code assumes |
|---|---|
| `Code` | product code |
| `Answer_DROPDOWN` | size in mm |
| `Answer_DROPDOWN2` | size in inches |
| `Answer_DROPDOWN3` | delivery |
| `Answer_DROPDOWN4` | price |
| `UnitDesc_Code` | pack size |

Davpack doesn't work that way. The classes are just numbered slots, and each page's header row (`div.headings`) says what the slots contain on that page. Here are four pages from the same subcategory (`standard-cardboard-boxes`):

| Page | `DROPDOWN2` | `DROPDOWN3` | `DROPDOWN4` |
|---|---|---|---|
| brown-sw | Int L×W×H (in) | Delivery | Box From (£) |
| double-wall-cartons | L×W×H (inches) | **Box From (£)** | **Sale (-%)** |
| brown-tw | **Ext L×W (mm)** | **Type** | Box From (£) |
| econobox-cartons | **Type** | **L×W×H (inches)** | Box From |

Only brown-sw matches what the code assumes. On the other pages, the values end up in the wrong fields.

### What that looks like in the database

- **double-wall-cartons (`AEBD001`):** `delivery: "0.42"` is really the price, and `price: "25%"` is really the sale discount.
- **brown-tw (`ATW00`):** `size_inch: "425 x325 x270"` is really the external size in mm, and `delivery: ""` is really the empty "Type" cell.
- **econobox-cartons:** there is a record with `code: "Ref"`, `size_mm: "L x W x H (mm)"` and so on. That's the header row stored as if it were a box (see section 2.1).

### How many layouts there are

I checked the header layout on 30 random pages out of the 909 links in `json_files/inner_product_links.json`. **29 of the 30 layouts were different.** Besides the labels changing, three structural variations showed up:

- **Missing slots:** `coloured-satchel-bags` has no `Answer_DROPDOWN3`, and `recycling-bins` has no `Answer_DROPDOWN4`.
- **Slots out of order in the HTML:** on `vacuum-packaging`, `potato-bags` and `recycling-bins`, `Answer_DROPDOWN3` comes before `Answer_DROPDOWN2`.
- **A different price column:** some pages (tape dispensers, stretch film dispensers, air cushions, strapping tools) have an extra `StandardPriceListStandardPrice_VatExclusivePrice` column labelled "Price", instead of the usual quantity price ladder.

Some of the sampled layouts:

| Page | `DROPDOWN` | `DROPDOWN2` | `DROPDOWN3` | `DROPDOWN4` |
|---|---|---|---|---|
| recycled-boxes-dw | L x W x H (mm) | L x W x H (inches) | Box From | Sale |
| brown-postal | Int L x W x H (mm) | PIP Format | Ext L x W (mm) | Box From (£) |
| white-pizza | Int L x W x H (mm) | PIP Format | Ext L x W x H (mm) | Finger Hole |
| purple-mailing-bags | W x L (mm) | PIP Format | Type | Colour |
| polyprop-machine-strap | W x Thickness x L | Colour | Break Strain | Core |
| grip-seal-bags-panel | W x L (mm) | Micron / Gauge | W x L (in) | Delivery |
| kraft-union-rolls | W x L (mm x m) | Type | Weight (gsm) | Colour |
| self-adhesive-kraft-tape | Colour | Width x Length | Adhesive | Unit From (£) |
| sw-a5-boxes | Int L x W x H (mm) | Style | *(empty)* | Colour |

Even the first slot isn't always a size (it can be "Colour", "Description" or "Material"), and the price can be in slot 3, in slot 4, or missing from the slots entirely. No fixed class-to-field mapping can handle this.

> **★ Insight**
> - **Use the header labels, not the class names.** The class tells you which slot a cell is in; the header text tells you what it means. Build a label-to-field map for every page.
> - **Parse row by row instead of column by column.** The current code collects each column across the whole table and then `zip`s the columns together. If one row is missing one cell, every row after it shifts by one, and `zip` cuts the extra rows off without any error. Going row by row means a missing cell only affects that one row.

## 2. Other bugs found along the way

### 2.1 The header row is parsed as data

`get_column_from_table` and `get_price_ranges` call `find_all` over all of `#ListBtm`, which includes the `div.headings` row. So:

- The first value in every column is the header label, which is how the `"Ref"` box got stored.
- `get_price_ranges` (`functions.py:101`) also treats the header's `.vc` block as a price group. That's where values like `"-10%5-9"` came from.

The two lists stay aligned only because both include the header. The `contains` check then stores the "Ref" record once, from whichever page comes first, and skips it on the others.

**Fix:** search for data only inside `div.Table`, and read the header only from `div.headings`.

### 2.2 Flat prices are spread across every tier

When a row has a single `div.IPVH` price, the code copies it into every quantity tier from the header (`1-4`, `5-9`, `10+`). That's why double-wall-cartons shows `4.69` for every tier, even though the header advertises −10% and −25% discounts. The stored data then claims there's no bulk discount, when really the page just shows one fixed price.

**Fix:** store it as `{"flat": 4.69}` and keep the tiered ladder only for rows that actually have one.

### 2.3 `break` should be `continue` (`main.py:32`)

```python
if not any(link in products_link for link in links_to_scrape):
    break
```

The loop stops at the first link that doesn't match. It only works now because all the matching links happen to come first in the list. If you add `single-wall` or `double-wall` back to `links_to_scrape`, those pages will never be reached.

### 2.4 Cells without a `<span>` crash the parser

`get_column_from_table` uses `code.span.text`. If a cell has no `<span>`, `code.span` is `None` and you get an `AttributeError`. That stops the whole run.

### 2.5 Records are never updated

```python
if not boxes_db_table.contains(Box.code == box["code"]):
    boxes_db_table.insert(box)
```

A box that's already stored is never overwritten (`main.py:39`). So even after the parser is fixed, the wrong records that are already in the database will stay wrong.

## 3. How I'd restructure the parser

### Step 1: read the header and build a column map

Read the `div.headings` row of each page and map each slot class to its label:

```
{
  "Code": "Ref",
  "Answer_DROPDOWN": "L x W x H (mm)",
  "Answer_DROPDOWN2": "L x W x H (inches)",
  "Answer_DROPDOWN3": "Box From (£)",
  "Answer_DROPDOWN4": "Sale (-%)",
  "UnitDesc_Code": "Pack",
}
```

Skip the non-data header blocks: `vc` (handled separately as the price ladder), `fav`, `QtyHead` and the "Add to Basket" link. Drop slots with an empty label, or keep them under a placeholder name.

### Step 2: parse one row at a time

Go through each row in `div.Table > div` (they alternate between the `alt` and `off` classes). For each cell, look up its class in the column map and read its text with `get_text(strip=True)`, which works whether or not there's a `<span>`. That gives one dict per row:

```
{"Ref": "AEBD001", "L x W x H (mm)": "200 x 140 x 140", "L x W x H (inches)": "7.9 x 5.5 x 5.5",
 "Box From (£)": "0.42", "Sale (-%)": "25%", "Pack": "15"}
```

A missing cell is just a missing key, so nothing shifts and no other row is affected. Reordered slots don't matter either, because cells are matched by class name, not by position.

### Step 3: normalise the labels with an ordered list of regex rules

Turn the page-specific labels into a fixed set of fields with an ordered list of `(regex, field)` rules. Match case-insensitively, and the first match wins:

| Header pattern | Canonical field |
|---|---|
| `^ref$` | `code` |
| `^ext .*mm` | `external_size_mm` |
| `l x w x h.*mm` | `internal_size_mm` |
| `\((in\|inches)\)` | `size_inch` |
| `box from\|unit from\|^price$` | `unit_price` |
| `sale` | `sale_pct` |
| `delivery` | `delivery` |
| `^pack$` | `pack_qty` |
| *anything else* | goes into `attributes{}` under its own label (Colour, PIP Format, Micron, Type…) |

The order matters: "Ext L x W (mm)" also matches the general mm pattern, so the more specific rule has to come first. Also normalise the label text before matching: lowercase it, collapse extra spaces, and remove the `�` character (a broken `£` sign that shows up in the raw HTML).

The `attributes` dict means product types you haven't written rules for (tape, bags, strapping) still get stored correctly. They just keep their original labels until you decide to give them a proper field.

### Step 4: keep the raw row as well

Store the raw `{label: value}` dict on each record, for example as `raw`. If a mapping rule turns out to be wrong, you can re-normalise everything from the database without scraping all 909 pages again.

### Step 5: parse the price ladder per row

- Read the quantity tiers from the header's `.vc` block: the `span.pvgh` text (`1-4`, `5-9`, …) and the `span.pvghp` discount (`-10%`, …).
- For each row, pair its own `.vc > div` values with those tiers. Do this inside the row loop from step 2, so a row's prices can never get mixed up with another row's.
- If the row has a single `div.IPVH` price, store `{"flat": price}`.
- If the page has the `StandardPriceListStandardPrice_VatExclusivePrice` column instead of a ladder, use that value as `unit_price` and leave the ladder empty.

An example of a full record:

```json
{
  "code": "ASW00",
  "internal_size_mm": "102 x 102 x 102",
  "size_inch": "4 x 4 x 4",
  "delivery": "1-3 Days",
  "unit_price": 0.30,
  "pack_qty": 25,
  "price_ladder": {"1-4": 10.22, "5-9": 9.20, "10-24": 8.69, "25-49": 7.67, "50+": 6.64},
  "ladder_discounts": {"5-9": "-10%", "10-24": "-15%", "25-49": "-25%", "50+": "-35%"},
  "attributes": {},
  "raw": {"Ref": "ASW00", "Int L x W x H (mm)": "102 x 102 x 102", "...": "..."},
  "page_url": "https://www.davpack.co.uk/cardboard-boxes/standard-cardboard-boxes/brown-sw.htm"
}
```

### Step 6: add validation and a log of unknown headers

After normalising, check that each value looks the way its field should:

- `unit_price` and the ladder values are numbers.
- Size fields look like `\d+(\.\d+)? x \d+...`.
- `code` isn't empty and isn't `"Ref"`.
- `sale_pct` ends in `%`.

Log any failures with the page URL and code instead of crashing, so one odd page doesn't stop the run.

Also write every header label that no rule matched to `json_files/unknown_headers.json`, with how many times it appeared and one example URL. The most common unknown labels are where to add the next rule. This makes extending the mapping a simple loop: scrape, read the log, add rules, re-normalise from `raw`.

### Step 7: change how the database is written

- Replace the `contains`/`insert` pair with `boxes_db_table.upsert(box, Box.code == box["code"])`, so re-running the scraper fixes old records.
- Wipe the current `boxes` table once before the first run with the new parser, since many of the stored records are wrong.
- Consider also storing `scraped_at` and the category/subcategory (from the URL path). That makes it possible to filter by product type later.

### Step 8: save downloaded HTML to disk while you develop the parser

You'll be re-running the parser a lot while you write the rules. Save each page's HTML to a local cache folder (keyed by URL) and read from it when the file exists. Parser runs then take seconds instead of minutes, and you avoid hitting davpack.co.uk 900 times for every small fix.

> **★ Insight**
> This splits the work into three layers:
> - **extract:** get whatever text is on the page into `{label: value}` rows
> - **normalise:** turn labels into meaningful fields
> - **validate:** check that each value looks right
>
> Website changes then only affect the extract layer, and new kinds of products only need new normalise rules. Keeping the raw data means a mistake in the rules can always be fixed later without re-scraping.

## 4. A good part to write yourself

The label-normalisation rules (step 3) are short, and they're where the real decisions are. Some questions to settle before writing them:

- Should "Int L x W x H (mm)" and "L x W x H (mm)" become the same field, or should internal and external sizes always stay separate?
- Is "Box From" the same thing as "Unit From" and "Price"?
- Should "Sale (-%)" be stored as text, or as a number like `0.25`?
- Should columns like "PIP Format", "Colour" and "Micron" get their own fields, or stay in `attributes`?

Running the unknown-headers log on the `standard-cardboard-boxes` pages first will show you which labels you actually need to handle.

## 5. Suggested order of work

1. Add the HTML cache (step 8), so the following steps are fast to test.
2. Fix `break` → `continue` (section 2.3).
3. Write the header reader and the row-by-row parser (steps 1–2). Check them on the four `standard-cardboard-boxes` pages from section 1.
4. Add the normalisation rules and the unknown-headers log (steps 3 and 6).
5. Add per-row price ladder parsing (step 5).
6. Switch to `upsert`, wipe the table, and do a full run (step 7).
7. Widen `links_to_scrape` one category at a time, checking the unknown-headers log after each.
