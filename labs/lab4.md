# Labs 3 + 4 · Pipeline submission

**Name:** Qiaochu (Poppy) Yang
**Due:** Sunday, November 22 at 11:59 PM

## Links

**A successful run of your pipeline** (Actions tab → the green run → copy the address):
https://github.com/qy2345-boop/data-infra-project/actions/runs/48101778214 (run #25)

**A deliberately failed run** (Run workflow with "Break the data on purpose" ticked → the red run → copy the address):
https://github.com/qy2345-boop/data-infra-project/actions/runs/48100226211 (run #24: three checks fail, "Nothing was published; yesterday's tables are untouched.")

**Your table on MotherDuck:** `course.main.station_summary`

## Reflections

Answer in a few sentences each. Specific beats long.

**1. Your checks.** Which of your checks would you be most worried to see fail, and what would go wrong for a user of your app if bad data got through?

The **no duplicate rows** check. Other failures are visible: a negative count or a missing station looks wrong right away. Duplicates are silent: if the same station-hour row came in twice, a station's total would double but still look believable. A user asking "which station is busiest?" or "how crowded is 14 St at 5 PM?" would get a confident, wrong answer.

**2. Run it twice.** What happens to your MotherDuck table if your pipeline runs twice in one day? How do you know?

Nothing doubles: the second run replaces the tables instead of adding to them. `pipeline.py` builds `raw` with `CREATE OR REPLACE TABLE` ("replace, never append") and publishes each table to MotherDuck with `CREATE OR REPLACE TABLE`. I can see it in the counts: on December 8 the pipeline ran three times (#23, #24 and #25), and `station_summary` still has one row per station, 121 rows. Run #24 was broken on purpose and published nothing, so the tables from #23 stayed in place until #25 replaced them.

**3. Your schedule.** How often does your source actually update? Is daily the right schedule for it, and would you take a full copy or only what's new?

The MTA publishes this dataset in batches with a delay, not hour by hour. Daily is more often than the source changes, but it is cheap and harmless because each run replaces the tables, and it picks up a new batch within a day. A full copy doesn't scale: Manhattan alone produces about 10,000 rows a day, so my 20,000-row cap covers only about two days. A 45-day window also made runs time out at the 15-minute limit on GitHub Actions, which is why I cut it to 14 days. Taking only what's new (rows after the latest `transit_timestamp` I already have) and appending them would let the tables grow to cover weeks, with an occasional full refresh in case the MTA revises past hours.

**4. What leaves your control.** Next week an AI model will see your table's description and users' questions. Is there anything in your data, or anything a user might type, that shouldn't be sent to a free AI service? Why or why not?

The data itself is safe to share: it is public MTA data, aggregated to station and hour, with no names, card numbers or individual trips. The risk is on the user side. Someone might type "I leave 123 Main St at 7:40 every morning, which station should I use?", which sends their address and routine to Google's free tier, which may keep or train on it. The app should tell users not to include personal details, and the AI only ever sees the question and table descriptions, never the MotherDuck token.

---

## Set up your secrets (once)

Your MotherDuck token is a password. It goes in two secret stores, **never** in a file, a notebook, or an AI chat.

**Get a token:** app.motherduck.com → your name (bottom left) → **Settings** → **Access Tokens** → **Create token**. Name it `codespaces`. Copy it.

**A. For your Codespace** (so `python pipeline.py` can publish):
github.com → your profile picture → **Settings** → **Codespaces** → **New secret**. Name `MOTHERDUCK_TOKEN`, paste the token, choose your course repo under **Repository access**, **Add secret**. Then restart your Codespace.

**B. For GitHub Actions** (so the daily run can publish):
your course repo on github.com → **Settings** (repo tab, not your profile) → **Secrets and variables** → **Actions** → **New repository secret**. Name `MOTHERDUCK_TOKEN`, paste the same token, **Add secret**.

If a token ever leaks, delete it in MotherDuck right away and make a new one (then update both secrets).

---

**Checklist before you submit**

- [ ] `project.toml` points to **your** API, with at least five checks of your own (each with a why) and at least three tables: one clean table and at least two analysis tables (trend, key metrics or ranking)
- [ ] `docs/findings.md`: three findings, each backed by one of your tables
- [ ] A green run and a red run on the Actions tab, both linked above
- [ ] `docs/data_dictionary.md` filled in for every table you publish
- [ ] This file answered
- [ ] No token anywhere in your files (tokens start with `eyJ`: search your repo with Cmd+Shift+F)
- [ ] Committed and pushed; repo URL submitted on CourseWorks
