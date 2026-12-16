# How the daily edition is produced

This file is the procedure the daily scheduled run follows. The site (`index.html`) never changes during a daily update: only files in `data/` are added or edited.

## When

Every day at about 07:00 Asia/Riyadh. The edition date is **today's date in Asia/Riyadh** (YYYY-MM-DD). It covers the world's political and economic news of roughly the previous 24 hours.

## Steps

1. Work out today's date in Asia/Riyadh. If `data/<date>.json` already exists, stop: today's edition is done.
2. Research with web search (several searches, extended mode for breadth): top world political news and top world economic/market news from the last 24 hours. Prefer original, established outlets (Reuters, AP, AFP, BBC, Al Jazeera, Bloomberg, Financial Times, Arab News, Asharq Al-Awsat, official central-bank or government sites). Cover several regions; do not let one story take several slots.
3. Write `data/<date>.json` in the schema below: **12 political** and **8 economic** stories, all in Modern Standard Arabic.
4. Add the date to `data/index.json`: put it first in `days`, set `latest` to it, and keep every older date.
5. Validate: the JSON parses, there are exactly 12 + 8 stories, every story has a `source.url` that came from your search results, every `lat`/`lon` is a number.
6. Commit with the message `عدد <date>` and push to `main`. GitHub Pages republishes within a minute or two.

## Editorial rules

- Neutral, factual wording. Report what was said or done and attribute claims ("قال", "وفق", "أعلن"). No opinion, no prediction, no loaded adjectives.
- Every story must come from a source you actually found today; never fill a slot from memory. If you cannot find 12 solid political stories, use fewer rather than inventing one, and the site will show what there is.
- Numbers (prices, index levels, percentages) must be copied exactly from the source, with the date they refer to.
- Titles: one line, under about 90 characters. Summaries: one to three sentences.
- `priority`: 1 for the 2–3 biggest stories of the day, 2 for important, 3 for the rest.

## Schema of `data/<date>.json`

```json
{
  "date": "2026-12-17",
  "generated_at": "2026-12-17T07:00:00+03:00",
  "brief": "ملخص اليوم في ثلاث جمل تقريباً",
  "figures": [
    {"label": "S&P 500", "value": 6893, "fmt": "0", "change": -1.30, "unit": ""},
    {"label": "خام برنت", "value": 83.2, "fmt": "1", "change": -1.9, "unit": "$"}
  ],
  "figures_note": "Which session these numbers are from, e.g. أسعار إغلاق الثلاثاء ١٥ ديسمبر",
  "political": [
    {
      "title": "…",
      "summary": "…",
      "region": "الشرق الأوسط | أوروبا | آسيا | أفريقيا | الأمريكتان | أوقيانوسيا | عالمي",
      "country": "اسم الدولة بالعربي",
      "lat": 24.71,
      "lon": 46.68,
      "priority": 1,
      "source": {"name": "Reuters", "url": "https://…"}
    }
  ],
  "economic": [ { "same fields as political" } ]
}
```

- `figures`: 4 to 8 market numbers found in today's sources (indices, oil, gold, a major currency or crypto). `fmt` is the number of decimals as a string. `change` is the percentage change (negative for a fall). Leave the array empty rather than guess a number.
- `region` must be one of the listed values so the region filter groups stories cleanly.
- `lat`/`lon`: the city where the story happened (capital if national).

## `data/index.json`

```json
{"latest": "2026-12-18", "days": ["2026-12-18", "2026-12-17"]}
```
