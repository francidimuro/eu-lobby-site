# Who lobbies the EU on digital policy?

**Live site: https://eu-lobby-site.onrender.com**

A searchable website of the **7,312 organisations** in the EU Transparency Register that say they lobby on EU **digital policy** (data exported 30 June 2026). Every organisation has its own page, and you can search by name or filter by category and country.

Built with Datasette and deployed on Render.

## What is on the site
- **List page:** all digital lobbyists, sorted by declared lobbying spending (descending)
- **Detail page:** one page per organisation
- **Search and filters:** full-text search, plus country and category filters
- **Policy areas:** a second, linked table, so you can see who lobbies on each policy area

## Data source
EU Transparency Register, https://transparency-register.europa.eu, open data XML export (30 June 2026)

## How I built it
1. **XML -> CSV** (convert XML to csv.ipynb)
2. Turned each `<interestRepresentative>` into one row (17,424 organisations → `csv/lobbyists.csv`)
3. Rounded staff numbers (the register stores values like 0.800000011920929
4. Kept only organisations lobbying on "Digital Economy and Society" -> created csv/tech_lobbyists.csv
5. **CSV -> database**
6. Used these commands in Terminal:
   ```
   uv pip install --python .venv/bin/python datasette sqlite-utils pandas
   sqlite-utils insert lobbyists.db lobbyists csv/tech_lobbyists.csv --csv --pk id
   sqlite-utils enable-fts lobbyists.db lobbyists name acronym goals policy_interests
   sqlite-utils insert lobbyists.db policy_areas csv/policy_areas.csv --csv
   sqlite-utils add-foreign-key lobbyists.db policy_areas lobbyist_id lobbyists id
   sqlite-utils create-index lobbyists.db policy_areas policy_area
   ```
7. **Website** `metadata.json` (titles, facets, and sorting), `templates` (custom homepage and organisation page) and  `static/eu-style.css` (EU format and colours)
8. **Test locally:**
 ```
.venv/bin/datasette lobbyists,db -m metadata.json --template-dir templates --static assets:static
 ```
10. **Deploy on Render:** pushed the repo (with `lobbyists.db` and `requirements.txt`) to GitHub, connected it on Render as a Web Service, and set this Start Command:
```
    datasette lobbyists.db -m metadata.json --template-dir templates --static assets:static --host 0.0.0.0 --port $PORT
    ```

## Some notes on the data
- Only companies, trade associations and unions declare their lobbying costs; **NGOs, think tanks and academics** report their total budget, and consultancies their revenue, so their cost columns are empty.
- Costs refer to each organisation's **last closed financial year** (mostly 2024-2025).
- **lobbying_staff_fte:** staff time spent on influencing EU policy, in full-time equivalents, as reported by each organisation (1.0 = one person full time; 0.5 = one person half time).
- **lobbying_costs_min / lobbying_costs_max:** the yearly lobbying-cost range each organisation declared, in euros. The top range ("€10 million or more") has no maximum, so the site sorts by the minimum. Otherwise the biggest spenders, like Meta, would drop to the bottom.
- All figures are **self-reported** by the organisations.
- Some non-tech companies also tick "Digital Economy and Society" because they lobby on digital rules too.
- The original **XML file** is not in this repo since it is over GitHub's 100 MB limit. However, it can be found here: https://data.europa.eu/data/datasets/transparency-register?locale=en.


## Time log:
- **Session 1 (14 Dec, 4 hours):** Downloaded the EU transparency Register XML and explored its structure. Wrote the notebook to parse the XML with ElementTree; fixed the invisible characters that crashed the parser; turned each organization into one row; filtered to "Digital ecoomy and society".
- **Session 1, continued (1 hour):** Built the SQLite database with sqlite-utils, ran Datasette locally, first push to GitHub.
- **Session 2 (15 Dec, 2 hours):** Wrote the notes on the data (cost ranges, self-reported figures), set up metadata (facets, sorting by lobbying costs), added custom templates and CSS, created the linked policy_areas table, deployed on Render.
- **Session 3 (15 Dec, 1 hour):** Small fixes to the homepage template.
- **Session 4 (18 Dec, 2 hours):** Found 1,548 website links missing https:// and fixed them; rebuilt the datavase; redeployed; tidied the repo; updated README.



## Use of AI
I wrote the data pipeline myself (XML parsing, cleaning, filtering, splitting the policy areas, building the database). I used AI assistance for the Datasette metadata.json, the HTML templates and CSS. 
