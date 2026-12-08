# Minutes Between · Architecture note

Qiaochu (Poppy) Yang · App: https://minutes-between.streamlit.app/ · Repo: https://github.com/qy2345-boop/data-infra-project

## About

Minutes Between answers one question in plain English: how crowded is each Manhattan subway station, and at what hour? Every morning GitHub Actions runs `pipeline.py`, which pulls MTA Subway Hourly Ridership from NY Open Data (Socrata API), runs six checks and publishes four tables to MotherDuck. A Streamlit app uses Gemini to turn a question into SQL, and shows the SQL and rows behind every answer.

## 01 · Data source: the dataset only counts entries

**Problem.** The MTA only counts people who tap in. Exits and transfers inside a station are not recorded, so a transfer hub like 14 St-Union Sq is more crowded than its numbers show.

**Approach.** I defined "crowding" as entries per station per hour, adding all payment methods and fare classes into one number. I also wrote the entries-only limit into the data dictionary, and the app states it in its answers.

**Tradeoff.** I chose to use only what was actually measured. Every number can be traced back to the source and is more trustworthy, at the cost of underestimating crowding at large transfer hubs.

## 02 · Pipeline: a smaller window, to finish within 15 minutes

**Problem.** This dataset is very fine-grained: one row is one station × one hour × one payment method × one fare class, about 10,000 rows a day for Manhattan alone. With an initial 45-day window, the first-page request timed out twice in my Codespace before succeeding on the third try; the run took 525 seconds (almost 9 minutes). On GitHub Actions, page one never arrived, and the run was cancelled at the 15-minute limit.

**Why.** To avoid gaps or overlaps between pages, the API sorts every matching row before returning page one. Sorting hundreds of thousands of rows takes minutes, and the wait grows with the window.

**Approach.** To finish every run within the 15-minute limit on GitHub Actions, I cut the window from 45 days to 14 and kept the 20,000-row cap.

**Tradeoff.** Every run now finishes reliably, but 20,000 rows fill up after about two days, so the app can't answer questions about commute patterns: there isn't even a week of data.

**Side effect.** Every run replaces the tables, so the numbers change from day to day: Times Sq totaled 205,887, 154,097 and 205,945 entries in three runs. The app's numbers should be read as a snapshot of one run, useful for comparing and reading patterns (the evening rush is busier than the morning), but not to be quoted as fixed values.

## 03 · App: translating users' words for the AI

**Problem.** Questions had to be very specific. The app couldn't understand "morning", because the data has no definition of morning; users had to ask for "the busiest hour" rather than "the busiest time", because the data is counted by hour.

**Approach.** I wrote rules for the AI in `app.toml`, such as 5 PM being hour 17 and riders meaning entries, and wrote a complete data dictionary. Guardrails: read-only SQL, at most 200 rows per answer.

**Improvement.** Based on peer review, I wrote users' everyday words into the rules: "morning" means 6 to 10 AM, and the "evening rush" means 4 to 7 PM.

**Tradeoff.** The more rules I write, the more questions the AI understands, but rules can never cover every way people talk.

## Known limits

**Short time span.** About two days of data, so it can't compare weekdays with weekends or show trends. Next step: load only new hours each day and add them to the tables, so they grow to cover weeks.

**Not real-time.** The MTA publishes historical data in batches, so the app can't answer "how crowded is it right now?"

**Limited scope.** Entries only, Manhattan only, and the MTA itself describes these figures as estimates.
