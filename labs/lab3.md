# Lab 3 · Reflection and project dataset choice

**Name:** Qiaochu (Poppy) Yang
**Due:** Sunday, November 15 at 11:59 PM

Answer in a few sentences each. Specific beats long.

**1. Your checks.** Which of your five checks would you be most worried to see fail, and what would go wrong downstream if it did?

The **keys unique** check (one row per station × hour × payment method × fare class). The other failures are loud: a negative number or a stale date is easy to spot. Duplicate rows are silent: every total still looks reasonable, just too high. In our subway game the ridership drives how crowded a station feels at a given hour, so duplicates would make some stations look twice as packed as they really are, and nobody would notice by looking at the map.

**2. Local vs. cloud.** Your data now lives in two places: `lab3.duckdb` in your Codespace and a table on MotherDuck. When would you want each one?

**Local (`lab3.duckdb`)** is my workbench: I use it while exploring the API, trying cleaning steps or testing checks, where breaking a table costs nothing and nobody depends on it. **MotherDuck** is the shared, published version: only data that passed all checks goes there, so a teammate, a scheduled pipeline or the app can read the same validated table without my Codespace running.

**3. The reading.** *Fundamentals of Data Engineering* Chapter 7 describes ingestion as more than "download the file": how often data arrives, whether you take a full copy or only what changed, and what happens when the source changes its format. Pick one of those and say how it applies to your API.

**Full copy vs. only what changed.** The MTA hourly ridership dataset only grows: new hours are added and old hours rarely change. Rows for every station, payment method and fare class add up quickly (Manhattan alone is about 10,000 rows a day), so downloading everything on every run is slow and wasteful. An incremental load fits better: remember the newest `transit_timestamp` I already have and ask the API only for rows after it. The risk is that if the MTA revises past hours, an incremental load would miss the correction, so an occasional full refresh of recent weeks would be a sensible safety net.

---

## Project dataset choice

**API name and link to its documentation:**
* Name: MTA Subway Hourly Ridership: Beginning 2025 (NY Open Data, dataset ID 5wq4-mkjj). It provides subway ridership estimates on an hourly basis by subway station complex and class of fare payment.
* Documentation: https://data.ny.gov/d/5wq4-mkjj (dataset page); https://dev.socrata.com/docs/paging (Socrata SODA API docs)

**The request URL you used** (no keys or tokens in it):
* Request URL: https://data.ny.gov/resource/5wq4-mkjj.json?$limit=5

**Sample response** (paste 1–2 records, or a short excerpt):

```
[
  {
    "transit_timestamp": "2025-05-23T00:00:00.000",
    "transit_mode": "subway",
    "station_complex_id": "100",
    "station_complex": "Hewes St (M,J)",
    "borough": "Brooklyn",
    "payment_method": "omny",
    "fare_class_category": "OMNY - Full Fare",
    "ridership": "12.0",
    "transfers": "0.0",
    "latitude": "40.70687",
    "longitude": "-73.95343",
    "georeference": {
      "type": "Point",
      "coordinates": [-73.95343, 40.70687]
    }
  },
  {
    "transit_timestamp": "2025-05-23T00:00:00.000",
    "transit_mode": "subway",
    "station_complex_id": "135",
    "station_complex": "Livonia Av (L)",
    "borough": "Brooklyn",
    "payment_method": "metrocard",
    "fare_class_category": "Metrocard - Full Fare",
    "ridership": "1.0",
    "transfers": "1.0",
    "latitude": "40.66404",
    "longitude": "-73.90057",
    "georeference": {
      "type": "Point",
      "coordinates": [-73.90057, 40.66404]
    }
  }
]

```

**What one row means (the grain):**
One row = one station complex × one hour × one payment method (OMNY or MetroCard) × one fare class category, with the number of riders who entered.
**Why it fits your project idea** (2–3 sentences):
The final project is an NYC subway sandbox game built on real city data, and this dataset gives hourly ridership for every station complex, so we can show realistic crowd levels that change with time of day. Because each row also has latitude and longitude, we can place the ridership directly on our subway map. The hourly detail also lets us design levels around real rush-hour patterns, like a commute that transfers at 14 St.
---

## Set up your MotherDuck token (do this once)

Your token is a password. It goes in a Codespaces secret, **never** in a notebook, a file, or an AI chat.

1. Go to **app.motherduck.com** → click your name (bottom left) → **Settings** → **Access Tokens** → **Create token**. Name it `codespaces`, then copy it.
2. Go to **github.com** → your profile picture → **Settings** → **Codespaces** (left menu) → **New secret**.
3. Name: `MOTHERDUCK_TOKEN` (GitHub shows secret names in capitals). Value: paste the token. Under **Repository access**, pick your course repo. Click **Add secret**.
4. Back in your Codespace, a banner may offer to reload. If not: **Cmd+Shift+P** → type **Rebuild** → choose **Codespaces: Rebuild Container**, or stop and restart the Codespace.
5. Rerun cell A7. It should print `rows_in_cloud`.

---

**Checklist before you submit**

- [ ] `notebooks/lab3_live_data.ipynb`: Part A run in class; Part B completed with your own API (two or more pages, five checks with a why for each, written to MotherDuck)
- [ ] This file answered, including the project dataset choice
- [ ] No token anywhere in your files: tokens start with `eyJ`, so search your repo (Cmd+Shift+F) for `eyJ`
- [ ] Notebook saved (Cmd+S), then committed and pushed
- [ ] Repo URL submitted on CourseWorks
