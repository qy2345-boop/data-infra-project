# Findings report

Three things your data shows, each backed by one of your published tables.
Next week you'll ask your AI app these questions and check whether it gets the same answers.

*Numbers from the pipeline run on December 8, 2026 (run #25). The pipeline replaces the tables every day, so later runs will give slightly different numbers.*

## Finding 1

**What I found** (one or two sentences, with a number):
Times Sq-42 St / Port Authority is the busiest subway station complex in Manhattan, with 161,265 entries in the latest run. Grand Central-42 St is second with 128,105, so the two 42nd Street hubs alone carry almost 290,000 entries.

**From table:** `course.main.station_summary`

**The query or row that shows it:**

```sql
SELECT station_complex, total_riders, avg_per_day
FROM course.main.station_summary
ORDER BY total_riders DESC
LIMIT 2;
```

**A question a user could ask the app to discover this:**
Which Manhattan subway station is the busiest?

## Finding 2

**What I found:**
The evening rush is much heavier than the morning rush. 5 PM is the busiest hour across Manhattan (307,433 average entries summed over all stations), almost double 8 AM (159,713), the busiest morning hour.

**From table:** `course.main.ridership_by_station_hour`

**The query or row that shows it:**

```sql
SELECT ride_hour, round(sum(avg_riders), 0) AS avg_riders
FROM course.main.ridership_by_station_hour
GROUP BY ride_hour
ORDER BY avg_riders DESC;
```

**A question a user could ask the app to discover this:**
What hour of the day is busiest across Manhattan, morning or evening?

## Finding 3

**What I found:**
14 St-Union Sq, the transfer station in our subway game's student commute level, is the fourth busiest station complex in Manhattan with 81,921 entries, just behind 34 St-Herald Sq (93,891). Because the data counts entries only, a transfer hub like this is likely even more crowded than its number shows.

**From table:** `course.main.top_stations`

**The query or row that shows it:**

```sql
SELECT station_complex, total_riders
FROM course.main.top_stations
ORDER BY total_riders DESC
LIMIT 5;
```

**A question a user could ask the app to discover this:**
How busy is 14 St-Union Sq compared with other Manhattan stations?

---

## What this data can't tell you

One limit a reader should know before trusting these findings (missing places, short time span, how values are collected):
The published tables cover only one to two days of data, not the full 14-day window: the pipeline stops at 20,000 rows, and Manhattan produces about 10,000 rows a day. These rankings and rush-hour patterns may not hold on other days (weekends, holidays). The numbers also count entries through the turnstile only, not exits or transfers inside a station.
