# China Trending Daily

**What China searched for each day, in English.** The Weibo hot search, Douyin hot list, Zhihu hot list, Bilibili trending and Kuaishou hot list, one CSV per day, every topic with its Chinese title, an English translation, its best rank, peak heat and how many hours it stayed on the list.

<!-- stats -->11 days, 9,618 rows, 2026-12-14 to 2026-12-24 (China dates). Updated daily.<!-- /stats -->

Browse the same days as web pages: [Weibo hot search in English](https://silklinedata.com/weibo-hot-search) · [all five lists by day](https://silklinedata.com/hot-search) · [微博热搜榜每日存档](https://silklinedata.com/zh/weibo-hot-search)

## Files

```
data/2026/12/2026-12-19.csv   one China day (00:00 to 23:59, UTC+8), all five lists
data/weibo-summaries.csv      one English paragraph per day on what Weibo talked about
```

| Column | Meaning |
|---|---|
| `date` | China date, YYYY-MM-DD |
| `platform` | Weibo, Zhihu, Douyin, Bilibili or Kuaishou |
| `position` | Place in the day's order on that list: best rank first, then longer on the list, then higher peak |
| `title_zh` | The title exactly as the platform showed it |
| `title_en` | English translation |
| `best_rank` | Highest rank the topic reached that day |
| `peak_heat` | Highest heat value the platform gave it that day (empty where the platform shows none) |
| `hours_on_list` | Hourly snapshots the topic appeared in |
| `first_hour_china`, `last_hour_china` | First and last hour it was on the list, China time; `23:00` means the 23:00 to 23:59 snapshot |
| `url` | The topic's page on the platform |

```python
import pandas as pd
day = pd.read_csv("https://raw.githubusercontent.com/silklinedata/china-trending-daily/main/data/2026/12/2026-12-19.csv")
day[day.platform == "Weibo"].head(10)[["title_zh", "title_en", "best_rank", "hours_on_list"]]
```

## How it is made

Each list is fetched at the start of every hour. A China day's snapshots are folded into one row per topic: its best rank, its peak heat and the hours it was on the list. Titles are translated the morning after (UTC), and the day is added here then. A small number of titles are left out of the English pages and of this dataset (politics, and private people named in a scandal); positions are numbered without gaps after them.

Weibo is hourly from 2026-12-15, the other four lists from 2026-12-19. Earlier files hold fewer snapshots.

## Live data

The current hour's lists, and 300+ other endpoints on Chinese and global platforms, are on the [Silkline API](https://silklinedata.com/endpoints/weibo/hot) and its [MCP server](https://github.com/silklinedata/silkline-mcp). Pay per record, no subscription.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Silkline (silklinedata.com)" with a link to https://silklinedata.com/hot-search. Titles are the platforms' public hot lists; the translations, summaries and the daily aggregation are ours.
