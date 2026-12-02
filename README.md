---
license: cc-by-4.0
pretty_name: Reinstate Christchurch Cathedral Rebuild Timeline
language:
- en
tags:
- christchurch
- earthquake-rebuild
- heritage
size_categories:
- n<1K
---

# Reinstate Christchurch Cathedral Rebuild Timeline

Dated entries from reinstate.org.nz, the site of the project to reinstate Christ Church Cathedral in Christchurch, New Zealand. Two kinds of entry share one table: milestones from the site's historic timeline, and dated news items from its news listing. One row per entry, each with a link to the page it came from.

Built from reinstate.org.nz only. Nothing was estimated. Headlines and text are quoted as the site publishes them.

The site's news section is an archive: its newest dated item is 23 December 2020, and the news pages say they are archived updates. Snapshot as of December 2026.

## File
`reinstate-cathedral-rebuild-timeline-2026-12-02.csv`, 92 rows: 15 timeline milestones and 77 news items.

| Column | Meaning |
|---|---|
| row_id | Stable row number |
| entry_type | "project history" for the timeline page, "news" for a news page |
| date_text | The date as the site words it, for example "December 23, 2020" or "1864 to 1865" |
| year | First four digit year in date_text, so rows can be sorted. Blank if the entry gives no year |
| title | Headline of the news page. Blank for timeline rows, which have no headline |
| detail | Timeline text after the dash, or the first paragraph of the news page, quoted as published |
| source_url | The page the row came from on reinstate.org.nz |
| verified_on | Date the page was read |

## Method
1. The 15 timeline rows come from the list under "Historic timeline: 1864 to today" on the history page. Each row keeps the site's date wording and the text that follows it.
2. The 77 news rows come from every dated item in the news listing. Each item was then opened on its own page: the headline, the date shown at the top of the page, and the first paragraph were read from that page, not from the listing.
3. A page that did not load, or showed no headline or no date, was dropped. None were dropped on 2 December 2026.
4. Sample rows were read back against the live pages after writing the file, with no mismatches.

## Limits
- Timeline rows cover 1864 to May 2020, and every news item is dated 2018 to 2020. The newest dated item on the site is 23 December 2020, and news pages carry a line saying they are archived updates. This is a record of what the site publishes, not a live status of the rebuild.
- The timeline text is the site's own wording, including dashes and its own phrasing.
- Some news pages repeat a headline that is close to another, because the project posted several updates with similar names.
- No value was filled in from memory, news archives or any other site.

## Licence and citation
CC BY 4.0. Creator: Reinstate. Source page: https://reinstate.org.nz/media-newsletters-videos-updates/ and https://reinstate.org.nz/project/history-timeline-earthquake-damaged-cathedral-christchurch/ . Each row links to its own page on reinstate.org.nz.

## Updates
A new version is published when the site adds dated news or changes a timeline entry.
