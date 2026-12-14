# Who lobbies the EU on digital policy?

**Live site: https://eu-lobby-site.onrender.com**

A searchable website of the **7,312 organisations** in the EU Transparency Register that say they lobby on EU **digital policy** (data exported 30 June 2026). Every organisation has its own page, and you can search by name or filter by category and country.

Built with Datasette and deployed on Render.

## What is on the site
- **List page:** all digital lobbyists, sorted by declared lobbying spending (descending)
- **Detail page:** one page per organisation
- **Search and filters:** full-text search, plus country and category filters

## Data source
EU Transparency Register, https://transparency-register.europa.eu, open data XML export (30 June 2026)

## How I built it
1. **XML -> CSV** (convert XML to csv.ipynb)
2. turned each `<interestRepresentative>` into one row (17,424 organisations → `lobbyists.csv`)
3. rounded staff numbers (the register stores values like 0.800000011920929
4. kept only organisations lobbying on "Digital Economy and Society" -> created tech_lobbyists.csv
5. **CSV -> database**
6. 6. used these commands in Terminal:
   ```uv pip install --python .venv/bin/python datasette sqlite-utils pandas
   sqlite-utils insert lobbyists.db lobbyists tech_lobbyists.csv --csv --pk id
   sqlite-utils enable-fts lobbyists.db lobbyists name acronym goals policy_interests
   ```
7. **Website** metadata.json and static/eu-style.css (EU format and colours)
8. **Deploy on Render**


## Some notes on the data
- only companies, trade associations and unions declare their lobbying costs; **NGOs, think tanks and academics** report their total budget, and consultancies their revenue, so their cost columns are empty.
- costs refer to each organisation's **last closed financial year** (mostly 2024-2025).
- **lobbying_staff_fte:** staff time spent on influencing EU policy, in full-time equivalents, as reported by each organisation (1.0 = one person full time; 0.5 = one person half time).
- **lobbying_costs_min / lobbying_costs_max:** the yearly lobbying-cost range each organisation declared, in euros. The top range ("€10 million or more") has no maximum, so the site sorts by the minimum. Otherwise the biggest spenders, like Meta, would drop to the bottom.
- all figures are **self-reported** by the organisations.
- some non-tech companies also tick "Digital Economy and Society" because they lobby on digital rules too.
- The original **XML file** is not in this repo since it is over GitHub's 100 MB limit. However, it can be found here: https://data.europa.eu/data/datasets/transparency-register?locale=en.

