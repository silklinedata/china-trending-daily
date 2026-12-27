# China Trending Daily

**What China searched for each day, in English.** The Weibo hot search, Douyin hot list, Zhihu hot list, Bilibili trending and Kuaishou hot list, one CSV per day, every topic with its Chinese title, an English translation, its best rank, peak heat and how many hours it stayed on the list. Every hour's list, with ranks, is in `data/hourly`.

<!-- stats -->13 days, 11,969 rows, 2026-12-14 to 2026-12-26 (China dates). Updated daily.<!-- /stats -->

Browse the same days as web pages: [Weibo hot search in English](https://silklinedata.com/weibo-hot-search) · [all five lists by day](https://silklinedata.com/hot-search) · [微博热搜榜每日存档](https://silklinedata.com/zh/weibo-hot-search)

## Files

```
data/2026/12/2026-12-19.csv   one China day (00:00 to 23:59, UTC+8), all five lists
data/weibo-summaries.csv      one English paragraph per day on what Weibo talked about
data/hourly/2026/12/2026-12-19.csv   every hour of that China day: each list as it stood, with ranks and heat
data/hourly/missing-hours.csv        the hours no list was fetched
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

The hourly files (one row per topic per hour):

| Column | Meaning |
|---|---|
| `date`, `hour_china` | China date and hour; `23:00` is the snapshot taken between 23:00 and 23:59 |
| `platform` | Weibo, Zhihu, Douyin, Bilibili or Kuaishou |
| `rank` | The topic's place on the list in that snapshot, as the platform numbered it |
| `heat` | The heat value the platform showed (empty where it shows none) |
| `title_zh`, `title_en` | The title as shown, and its English translation |

```python
import pandas as pd
day = pd.read_csv("https://raw.githubusercontent.com/silklinedata/china-trending-daily/main/data/2026/12/2026-12-19.csv")
day[day.platform == "Weibo"].head(10)[["title_zh", "title_en", "best_rank", "hours_on_list"]]
```

## How it is made

Each list is fetched at the start of every hour. A China day's snapshots are folded into one row per topic: its best rank, its peak heat and the hours it was on the list. Titles are translated the morning after (UTC), and the day is added here then.

Every hour is there from 2026-12-15 for Weibo and from 2026-12-19 for the other four lists, except the hours in `missing-hours.csv`. The daily files before those dates hold fewer snapshots, and there are no hourly files for them.

## Before you use it for research

The questions follow [Datasheets for Datasets](https://arxiv.org/abs/1803.09010).

**What is left out, and by whom?** From 2026-12-26 on, nothing is left out. In the days up to 2026-12-25 we left some titles out of both sets of files: those about Chinese state leaders, the Party, or the politics of Taiwan, Hong Kong, Xinjiang and Tibet; sexual or graphic content about a private person; and private people named in an accusation, a crime or a scandal. We chose them, title by title, when we translated. This was our choice and says nothing about what a platform removed. **Do not use this dataset to measure political content or censorship.**

**Can I see where a title was left out?** For the days up to 2026-12-25, in the hourly files, usually. Ranks are the platform's own, so a missing rank in an hour is a title we left out (up to 2026-12-25) or a second entry with the same title. In the daily files `position` is numbered without gaps.

**Why did a topic leave a list?** We cannot tell. Fading interest, ranking rules and removal look the same here.

**What counts as one topic?** One exact title. A reworded title is a new topic, and one event often has several.

**What is not in a list?** Entries the platform pinned or promoted without a rank. Weibo's label (new, hot) is not included.

**Who translated the titles?** An AI model, following written rules: literal, names kept, nothing added. Check the Chinese before you quote one.

**Will it change?** A day is added every day. A past day can be corrected; git history keeps every version, so cite the commit you used.

**What has it been used for?** [How long do Chinese trending topics last?](https://silklinedata.com/reports/chinese-hot-list-lifespan), a report that follows 2,762 topics for 48 hours each. It counts every title, so the same sum over these files comes out slightly different.

**Who runs it, and why?** Silkline, a company that sells data APIs for Chinese platforms. The files are free and stay free under the license below. Corrections and questions: hello@silklinedata.com, or an issue here.

## Live data

The current hour's lists, and 300+ other endpoints on Chinese and global platforms, are on the [Silkline API](https://silklinedata.com/endpoints/weibo/hot) and its [MCP server](https://github.com/silklinedata/silkline-mcp). Pay per record, no subscription.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Silkline (silklinedata.com)" with a link to https://silklinedata.com/hot-search. Titles are the platforms' public hot lists; the translations, summaries and the daily aggregation are ours.
