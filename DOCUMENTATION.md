# P5 — Google Maps Lead List (Built the Legal Way): Full Documentation

I am Muhammad Hashir. This document explains my lead list project in full detail. It covers the problem, the data source, the code, the database, the checks, and the honest limits.

The short README in this repo gives the quick summary. This file gives the complete detail behind it.

One point comes first, because the project name can mislead. This list is **not** scraped from Google Maps. Scraping Google Maps breaks its terms of service, so I never do it. The sample data comes from OpenStreetMap, through its official Nominatim API. The columns match what a lead list buyer asks for. For a real order, ratings come from the Google Places API with the client's own key. Ratings are never invented.

## 1. Overview

I built a lead list builder for local businesses. A buyer gives me a city or area and a niche, for example cafes in one neighbourhood. My code pulls matching businesses from a public map source. It stores every listing with its source link. It then builds a sortable Excel sheet that a sales team can call from.

For this sample, I used one area and three niches:

- Area: Gulberg, Lahore, Pakistan.
- Niches: cafes, restaurants, and bakeries.
- Source date: 1 November 2026.
- Result: 74 leads.

The split is 25 cafes, 25 bakeries, and 24 restaurants. The fetcher asks for up to 25 results per niche. That cap is deliberate. No single niche can crowd out the others.

Each lead carries the business name, niche, phone, website, address, city, latitude, longitude, rating, and a source link back to OpenStreetMap. Phone and website are blank where the source has none. Only 5 of the 74 leads carry a phone number. Only 4 carry a website. Every rating reads `n/a`, because OpenStreetMap has no ratings.

That thin contact coverage is the honest finding of this sample. I do not hide it, and I do not pad it. The template is built so a real order can enrich contacts and ratings from proper sources, with the columns already in place.

This is a SAMPLE delivery. The Gulberg listings prove the method. The template is what a client buys.

## 2. Business problem

A sales team needs a list of businesses it can actually call, in one city and one niche. Building that list by hand is slow. A person searches one business at a time, copies names into a sheet, and ends with a handful of rows. Numbers go stale. Branches get missed. Nobody can tell where a row came from, so nobody can check it.

The business question behind this project is simple:

> Give me a list of businesses I can actually call, in this city and this niche.

There are four needs inside that one question:

1. Coverage. The whole area and niche in one run, not a handful of names.
2. Contact details. Phone and website where they honestly exist.
3. No silent duplicates. The same business must not appear twice, but separate branches of one brand must both stay. Each branch is a real lead.
4. Proof. Every row must trace back to its source, so any entry can be checked in one click.

There is also a legal need. Many sellers scrape Google Maps to build these lists. That breaks Google's terms. A list built that way puts the buyer's business at risk. My approach uses public map data under its licence, and the official Google Places API, with the client's own key, when Google ratings are wanted.

## 3. What it delivers

This project delivers four things.

First, the Excel lead sheet: `outputs/leads_SAMPLE.xlsx`. It is committed in this repo. It has three sheets:

- `Leads` — 74 lead rows plus a header, in an Excel Table named `Leads`, with filters. Columns: Business name, Niche, Phone, Website, Address, City, Latitude, Longitude, Rating (source), Source link. Rows are sorted by niche, then business name.
- `Summary` — one row per niche, plus a TOTAL row. Columns: Niche, Leads, With phone, With website. Every count is a live formula over the Leads sheet. If a user edits or adds a lead, the summary stays correct.
- `Read me` — one wrapped note. It states the source, the date, why ratings read `n/a`, why some phone and website cells are blank, and why same-name rows are branches, not duplicates.

Second, the raw source file: `data/raw/leads_raw.json`. It holds the 74 listings exactly as the fetcher cleaned them. It is committed in this repo. Anyone can audit the sheet back to this file, and from there to the OpenStreetMap link on each row.

Third, the lead database: `data/processed/leads.db`. It is a SQLite file with one table, `leads`, one row per OpenStreetMap object. This file is local-only. It is not in this repo. The schema is in `sql/schema.sql`, and the fetcher rebuilds the database on each run.

Fourth, the reproducible code in `src/`:

- `src/fetch_leads.py` — searches per niche, enriches each listing, dedupes, and writes the raw JSON and the database.
- `src/build_excel.py` — builds the Excel workbook from the database.
- `src/checks.py` — 13 data-quality checks as code.

There is also `PACKAGE-NOTE.md`. It describes how I package this work as a service: three tiers, what each tier includes, and what the buyer sends me. It is part of the repo, but it is not part of the pipeline.

## 4. Data

The data source is OpenStreetMap, fetched on 1 November 2026 through the Nominatim search and details APIs. The licence is ODbL 1.0, © OpenStreetMap contributors. Business names, addresses, and coordinates belong to that public map.

The fetch was polite, per the Nominatim usage policy:

- At most one request per second. The code sleeps 1.1 seconds between calls.
- A labelled User-Agent: `hasho-portfolio-sample-p5/1.0 (portfolio demo; contact: portfolio sample)`.
- A 30 second timeout on each request.

The three search queries are fixed in the code:

- `cafe in Gulberg, Lahore, Pakistan`
- `restaurant in Gulberg, Lahore, Pakistan`
- `bakery in Gulberg, Lahore, Pakistan`

Each query asks for at most 25 results, with address details. That gives at most 75 search hits. The final list holds 74 leads. One hit did not survive cleaning, because a lead with no business name is dropped. The list was not padded back to 75.

What I collect for each lead:

| Field | Source |
|---|---|
| Business name | Search result name, or the details local name |
| Niche | The query that found it: cafe, restaurant, or bakery |
| Phone | Details extra tags: `phone`, else `contact:phone` |
| Website | Details extra tags: `website`, else `contact:website` |
| Address | Nominatim display name |
| City | Address city, else town, else county |
| Latitude, longitude | Search result coordinates |
| Rating | Always `n/a` in this sample |
| Source link | `https://www.openstreetmap.org/<type>/<id>` |

Coverage facts:

| Item | Value |
|---|---|
| Leads | 74 |
| Cafes / bakeries / restaurants | 25 / 25 / 24 |
| Distinct business names | 63, ignoring capitalisation and surrounding whitespace |
| With phone | 5 of 74 |
| With website | 4 of 74 |
| With rating | 0 of 74, all `n/a` |
| Addresses naming Gulberg | 51 of 74 |
| Addresses not naming Gulberg | 23 of 74 |

Names are verbatim from OpenStreetMap, quirks included. Addresses are Nominatim display names in mixed Urdu and Latin script. The city field also comes back in Urdu script for this area. I keep the source text as it is, rather than rewriting it into something it did not say.

All of this is SAMPLE data, labelled SAMPLE in the file name and inside the workbook.

## 5. Architecture / pipeline

The pipeline has three steps. Each step is one script.

Step 1 — Fetch. `src/fetch_leads.py` runs the three niche searches. It collects the hits into a dictionary keyed by the OpenStreetMap object: its type plus its id. That key is the dedupe rule. If two searches return the same object, it enters once, under the niche that found it first.

Then the fetcher asks the Nominatim details API about each object, one at a time. The details call asks for extra tags. Those tags carry the phone and website, when the map has them. If a details call fails, the code prints the failure and continues with empty enrichment. A failed details call never kills the run, and never invents contact details.

After enrichment, leads with no business name are dropped. The rest are sorted by niche, then by name ignoring capitalisation. The fetcher writes `data/raw/leads_raw.json`, then rebuilds the SQLite database from the same list. Rebuilding means the old database file is deleted and recreated from `sql/schema.sql`. A re-fetch replaces the sample; it does not merge into it.

The fetcher uses only the Python standard library. It uses `urllib` for the API calls. It needs no pip installs.

Step 2 — Build the sheet. `src/build_excel.py` reads the database and writes the workbook with openpyxl, pinned in `requirements.txt` as `openpyxl==3.1.2`. Leads are ordered by niche, then business name. The Summary counts are written as formulas, not pasted values.

Step 3 — Check. `src/checks.py` reopens the database and the Excel file and runs 13 checks. It exits with a non-zero code if any check fails.

The flow looks like this:

```text
OpenStreetMap Nominatim API (search + details, 1 request/second)
        |
        v
src/fetch_leads.py  (dedupe by OSM object, drop nameless leads)
        |
        +--> data/raw/leads_raw.json      (74 listings, in repo)
        +--> data/processed/leads.db      (SQLite, local-only)
                    |
                    +--> src/build_excel.py --> outputs/leads_SAMPLE.xlsx
                    +--> src/checks.py      --> 13 checks, pass or fail
```

Every script finds the project root from its own file path. So the scripts work from a fresh clone without hard-coded paths on my machine.

## 6. Database design

The database is SQLite. It has one table. The schema lives in `sql/schema.sql`:

```sql
CREATE TABLE leads (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    business_name TEXT NOT NULL,
    niche TEXT NOT NULL,
    phone TEXT DEFAULT '',
    website TEXT DEFAULT '',
    address TEXT DEFAULT '',
    city TEXT DEFAULT '',
    latitude TEXT DEFAULT '',
    longitude TEXT DEFAULT '',
    rating TEXT NOT NULL DEFAULT 'n/a',
    osm_url TEXT DEFAULT ''
);
```

Column meanings:

| Column | Meaning |
|---|---|
| `id` | Row number, assigned by SQLite. |
| `business_name` | Business name as listed on OpenStreetMap, trimmed of surrounding whitespace. |
| `niche` | `cafe`, `restaurant`, or `bakery` in this sample. |
| `phone` | Phone from the map tags, or empty text. |
| `website` | Website from the map tags, or empty text. |
| `address` | Nominatim display name, mixed Urdu and Latin script. |
| `city` | City, town, or county from the address details. |
| `latitude`, `longitude` | Coordinates, stored as text exactly as the API returned them. |
| `rating` | `n/a` for every row in this sample. |
| `osm_url` | Source link to the OpenStreetMap object. |

Design choices, stated plainly:

- One table is enough here. A lead is one flat record. There is no second entity to join.
- Empty text means "the source has none". Phone, website, address, city, and coordinates default to empty text, not null. The Excel builder counts a contact only when the cell holds text, so blanks never inflate the counts.
- Rating is text, not a number. That is deliberate. `n/a` is an honest value, and a numeric column would pressure the code to invent a number. On a real order, this column holds the Places API rating and its source.
- Coordinates are text. They are carried for mapping and for the branch check, not for arithmetic. Keeping the API's exact text avoids silent rounding.
- The schema has no unique constraint on `osm_url`. Dedupe happens in the fetcher, by object key, before insert. The checks then prove no two rows share a source link.

The database file is not in this repo. The raw JSON and the Excel sheet are in the repo, so the sample can be audited without the database. Running the fetcher rebuilds the database.

## 7. Transformation & analysis logic

The logic is careful extraction, honest cleaning, and formula-driven summary. Here is exactly what the code does.

Dedupe by object, not by name. The dedupe key is the OpenStreetMap type plus id. Two rows with the same name but different objects both stay. That is correct for lead lists. They are separate branches at different coordinates, and each branch can be called.

The sample proves why this matters. There are 74 leads but only 63 distinct names, counted ignoring capitalisation and surrounding whitespace. The 11 extra rows are branches. For example, "Gourmet Bakers & Sweets" appears 3 times, "Kitchen Cuisine" 3 times, and "gourmet" 4 times. A name-based dedupe would silently drop real branches.

Name cleaning is minimal and deliberate. Surrounding whitespace is stripped, because OpenStreetMap names sometimes carry a trailing space. Without the strip, "gourmet " and "gourmet" would count as different businesses. Capitalisation is left as the source wrote it. "Shezan bakery" and "Shezan Bakery" both appear. The distinct-name count ignores capitalisation for that reason, but the sheet shows the names verbatim.

Contact extraction tries two tag names each. Phone comes from `phone`, else `contact:phone`. Website comes from `website`, else `contact:website`. The first non-empty value wins. If neither exists, the field stays empty. Nothing is guessed from the business name or address.

City extraction falls back in order: city, then town, then county. For this area, the values come back in Urdu script. The 74 leads split across three city values: 57, 12, and 5 rows.

Sorting is by niche, then business name. The fetcher sorts ignoring capitalisation. The Excel builder orders by niche, then name in the database's order. The result is a sheet a caller can scan niche by niche.

The Summary sheet uses live formulas. For each niche row:

- Leads: `COUNTIF` over the niche column of the Leads sheet.
- With phone: `SUMPRODUCT` over rows in that niche where the phone cell length is above zero.
- With website: the same pattern over the website column.

The length test matters. A plain not-equal test would also count empty-string cells. `LEN(...) > 0` counts only cells that hold real text. The TOTAL row sums the three niche rows.

There is no scoring or ranking model in this project. Leads are not ranked by quality, because the source has no ratings to rank by. Inventing a score would be dishonest. On a real order with Places API ratings, ranking becomes possible, and the rating column is already there for it.

## 8. Outputs

Output 1: `outputs/leads_SAMPLE.xlsx`. This is the main deliverable, and it is committed in this repo.

- `Leads` sheet: range A1:J75. That is the header plus 74 leads, across 10 columns. The data sits in an Excel Table named `Leads`. The header row is frozen.
- `Summary` sheet: range A1:D5. Header, three niche rows, and a TOTAL row. All 12 count cells are live formulas over the Leads sheet.
- `Read me` sheet: one note cell, wrapped, explaining the source and the honest gaps.

Output 2: `data/raw/leads_raw.json`. The 74 cleaned listings, committed in this repo. Each record has the same 10 fields as the database, minus the row id.

Output 3: the local database, `data/processed/leads.db`. One table, 74 rows. It is not in this repo, as explained in the Database design section.

The word SAMPLE stays on the Excel file name and in the Read me sheet. The template is the product. The Gulberg listings are the proof.

## 9. Data-quality checks

`src/checks.py` holds 13 checks as code. I run it before any delivery. It prints PASS or FAIL for each check, with detail. It exits with a non-zero code if any check fails.

Checks 1 to 10 cover the database:

1. Lead count equals 74.
2. Niche split is bakery 25, cafe 25, restaurant 24.
3. Distinct names equal 63, ignoring capitalisation and surrounding whitespace.
4. Every row has a name, an address, and an OpenStreetMap link.
5. No duplicate OpenStreetMap links. Dedupe by object held.
6. All ratings honestly read `n/a`.
7. Phones equal 5.
8. Websites equal 4.
9. Same-name rows are separate branches. For every repeated name, the number of rows equals the number of distinct coordinate pairs.
10. 51 addresses name Gulberg, in Latin or Urdu script, and 23 do not.

Checks 11 to 13 cover the Excel deliverable:

11. Excel rows equal 74.
12. Excel names match the database names exactly, as a multiset. Order may differ; the set of names may not.
13. Summary per-niche counts and totals are formulas, not pasted values. Every count cell must start with `=`.

On the sample data, all 13 checks pass. The exact results are listed in the Results section.

One honest note about the checks: they are written for this frozen sample. They expect exactly 74 leads, the 25/25/24 split, 5 phones, and 4 websites. A live re-fetch will return whatever OpenStreetMap holds that day, so these checks will likely fail after a re-fetch. That failure means "the sample changed", not "the code broke". For a real client list, I set the expected counts from that delivery's fetch log.

## 10. How to run / reproduce

From a fresh clone of this repo, five steps:

1. Install the one dependency: `pip install -r requirements.txt`. That installs openpyxl 3.1.2, used by the Excel builder and the checks. The fetcher itself needs only Python 3.
2. Fetch the leads: `python3 src/fetch_leads.py`. This calls the live Nominatim API at one request per second, so it takes about 3 minutes. It overwrites `data/raw/leads_raw.json` and rebuilds `data/processed/leads.db`. Because the source is live, the count may differ from 74.
3. Build the sheet: `python3 src/build_excel.py`. This writes `outputs/leads_SAMPLE.xlsx` from the database.
4. Check the data: `python3 src/checks.py`. Note the honest limit from the checks section: the expected counts match the frozen 1 November 2026 sample, so a fresh live fetch will likely fail some checks until the expectations are updated.
5. To reuse it for a real client, change the queries in `src/fetch_leads.py` to the client's area and niches, and fill ratings and contacts from the Google Places API with the client's key. The schema and the Excel builder need no changes.

If you only want the deliverable, open `outputs/leads_SAMPLE.xlsx`. It is already in the repo. No install and no fetch are needed for that.

One gap to know before running: a fresh clone has no database file, and no script rebuilds the database from the committed raw JSON. So steps 3 and 4 need step 2 first, even though the raw JSON for the sample is already in the repo. I have left the code untouched in this documentation pass, and I note the gap here instead.

## 11. Results

Here are the verified results from the frozen sample. I recomputed each number from the database, the raw JSON, and the Excel file.

Coverage:

- 74 leads in total.
- Cafes: 25. Bakeries: 25. Restaurants: 24.
- 63 distinct business names, ignoring capitalisation and surrounding whitespace.
- 11 rows are extra branches of repeated names, not duplicates.

Repeated names, with row counts:

- "gourmet": 4 rows.
- "Gourmet Bakers & Sweets": 3 rows.
- "Kitchen Cuisine": 3 rows.
- "Cakes & Bakes": 2 rows.
- "Shezan Bakery": 2 rows, counting both capitalisations.
- "Tabaq Restaurant": 2 rows.
- One Urdu-script name, Gloria Jean's in Urdu script: 2 rows.

Every repeated name sits at distinct coordinates. The branch check proves it: for each repeated name, row count equals distinct coordinate count.

Contact coverage, by niche:

| Niche | Leads | With phone | With website | Distinct names |
|---|---|---|---|---|
| Bakery | 25 | 2 | 2 | 16 |
| Cafe | 25 | 2 | 1 | 24 |
| Restaurant | 24 | 1 | 1 | 23 |
| Total | 74 | 5 | 4 | 63 overall |

Ratings: 74 of 74 read `n/a`. OpenStreetMap has no ratings, and none were invented.

Area honesty: 51 of the 74 addresses name Gulberg, in Latin or Urdu script. 23 do not. A few name adjacent areas instead. "Gulberg" here is the search area given to Nominatim, not a verified boundary. Nominatim returns near matches too.

Checks run: `python3 src/checks.py` passes all 13 checks. Lead count 74, split 25/25/24, 63 distinct names, every row has name, address, and source link, no duplicate source links, all ratings `n/a`, 5 phones, 4 websites, same-name rows are separate branches, 51 addresses name Gulberg, Excel holds 74 rows, Excel names match the database, and Summary counts are live formulas.

I also reopened the Excel file independently. The Leads sheet spans A1:J75 with the 10 expected headers. The Summary sheet spans A1:D5, and its 12 count cells are formulas over rows 2 to 75 of the Leads sheet. The raw JSON holds 74 records with the same niche split: 25 bakery, 25 cafe, 24 restaurant.

## 12. Limitations & honest notes

This list is not scraped from Google Maps, and it never will be. The name of the project matches what buyers ask for. The method is the legal one: OpenStreetMap data under the ODbL licence, and the Google Places API with the client's own key for Google ratings on a real order.

Contact coverage is thin. Only 5 of 74 leads have a phone, and 4 have a website. That is what OpenStreetMap holds for this area. It is not a gap in the fetcher. A seller who promises phone and website for every lead from a free map source is overselling. A real order enriches contacts from the client's own sources or the Places API.

There are no ratings. Every rating reads `n/a`. Without ratings, leads cannot be ranked by quality. I do not invent a score to fill that gap.

"Gulberg" is a search area, not a verified boundary. 23 of the 74 addresses do not name Gulberg, and a few name adjacent areas such as Ichhra, Model Town, or DHA Phase 3. A real order should filter by an agreed boundary before calling.

Names and addresses are verbatim from the source. Capitalisation quirks stay. Addresses mix Urdu and Latin script. The city field is in Urdu script for this area. Cleaning that into tidy English would mean rewriting source data, so I keep it as returned and say so.

Re-fetching is live. OpenStreetMap changes over time, so a re-run may return a different count than 74. The 74-lead sample is the frozen 1 November 2026 snapshot in the raw JSON and the Excel sheet. A re-fetch overwrites both the raw JSON and the database. It does not keep the old sample.

The per-niche cap is 25. That keeps the sample balanced, but it also means a niche with more than 25 businesses in the area is cut at 25. A real order sets the cap from the tier the buyer chose.

A fresh clone has no database, and no script rebuilds it from the committed raw JSON. The Excel builder and the checks need the database, so the fetcher must run first. That is a real gap in the reproduce path. I note it here rather than hiding it.

The checks expect this sample's exact counts. They are delivery checks for the frozen sample, not general rules for every lead list.

## 13. File structure

Files in this repo:

```text
p5-google-maps-lead-list/
├── .gitignore                  # keeps caches and virtualenvs out of the repo
├── LICENSE                     # proprietary licence
├── PACKAGE-NOTE.md             # service tiers and delivery promise
├── README.md                   # short project summary
├── DOCUMENTATION.md            # this full documentation
├── requirements.txt            # openpyxl==3.1.2 (Excel builder and checks)
├── data/
│   ├── README.md               # data dictionary and licence note
│   └── raw/
│       └── leads_raw.json      # 74 cleaned listings from the fetcher
├── outputs/
│   ├── .gitkeep                # keeps the outputs folder in the repo
│   └── leads_SAMPLE.xlsx       # the deliverable lead sheet
├── sql/
│   └── schema.sql              # leads table schema
└── src/
    ├── build_excel.py          # builds the Excel sheet from the DB
    ├── checks.py               # 13 data-quality checks
    └── fetch_leads.py          # Nominatim fetcher (stdlib only)
```

Local-only files, generated by running the code, not in the repo:

```text
data/processed/leads.db   # SQLite lead store (74 rows, one leads table)
```

The raw JSON and the Excel sheet are the generated files that are committed. They are the audit trail and the deliverable, so they belong in the repo where a buyer can check them.
