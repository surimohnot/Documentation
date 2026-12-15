---
title: "Sort and filter episodes"
---

You decide which episodes a player shows and in what order. The free plugin sorts episodes and filters them by title. Pro adds seasons, categories and a checklist of single episodes.

All of these options are in **Sort & Filter Options**, in the block, the widget, Elementor and the Shortcode Generator. They apply to players that show a feed or posts. A player for a single file has nothing to sort.

## Sort episodes

Choose an order in **Sort Podcast Episodes By**:

| Choice | Order | Shortcode value |
| --- | --- | --- |
| **Date Descending** | Newest first (the default) | `sort_date_desc` |
| **Date Ascending** | Oldest first, good for a series meant to be heard in order | `sort_date_asc` |
| **Title Ascending** | A to Z | `sort_title_asc` |
| **Title Descending** | Z to A | `sort_title_desc` |
| **Do Not Sort** | The order of your feed | `no_sort` |
| **Reverse Sort** | The order of your feed, reversed | `reverse_sort` |

```
[[podcastplayer feed_url="https://example.com/feed.xml" sortby="sort_date_asc"]]
```

## Show only episodes with a word in the title

Type a word or phrase in **Only show episodes whose title contains**. The player shows only the episodes whose titles contain it. Capital letters don't matter.

```
[[podcastplayer feed_url="https://example.com/feed.xml" filterby="interview"]]
```

This also works for showing a single episode. See [Display a single episode](/docs/display-single-episode/).

## How many episodes, and where to start

| Option | What it does | Shortcode |
| --- | --- | --- |
| **Episodes to show at a time** | How many show at first, and how many each Load More click adds. | `number="8"` |
| **Episodes to skip from the beginning** | Skip this many from the top of the list. | `offset="1"` |

## What plays next

**Autoplay Behavior** decides what happens when an episode ends:

| Choice | What happens | Shortcode value |
| --- | --- | --- |
| **Default (Follow visual list order)** | The next episode in the list plays. | leave empty |
| **Reverse (Opposite of visual list order)** | The episode above plays. Useful when the list shows newest first but people listen oldest first. | `reverse` |
| **Disabled (No autoplay)** | Nothing plays next. | `disable` |

## Choose seasons and categories (Pro)

If your feed sorts episodes into seasons or categories, a feed player can show just some of them.

1. Make sure the player uses your feed (**From Feed**).
2. Open **Sort & Filter Options**.
3. In **Select Seasons to be displayed**, untick **Show All Seasons**, then tick the seasons you want.
4. In **Select Categories to be displayed**, untick **Show All Categories**, then tick the categories you want.
5. Save.

The season and category lists come from your feed. If a list is empty, your feed doesn't have seasons or categories.

```
[[podcastplayer feed_url="https://example.com/feed.xml" seasons="1,2" categories="Interviews"]]
```

## Pick single episodes (Pro)

You can tick exact episodes from a list, and either show only those or hide them.

1. Set up the player's source first, and any season, category or title filter. The episode list follows those choices.
2. In **Select Episodes to be displayed**, untick **Show All Episodes**.
3. Tick the episodes you want.
4. Choose what to do with them: show only the ticked episodes, or hide them and show the rest. In the block this is **Show or Hide above selected episodes**; elsewhere it's **What should happen to selected episodes?**
5. Save.

**Note:** Hiding ticked episodes works in the block, the widget, Elementor and the Shortcode Generator. A shortcode you type yourself can only show chosen episodes, not hide them.

In a shortcode, you can choose episodes by their episode number in the feed. For season 2, episode 6, write `2-6`:

```
[[podcastplayer feed_url="https://example.com/feed.xml" episodes="2-6,2-7"]]
```

## Players built from posts (Pro)

For a player that uses your posts, choose the posts with **Select Post Type**, **Get Episodes by Taxonomy** and **Select Terms**. For example: post type **Posts**, taxonomy **Categories**, term **Episodes**. Sorting, the title filter and the episode checklist then work on those posts. See [Build a player from your posts](/docs/display-player-from-wp-posts/).

## The order filters apply

The player works through your choices in this order:

1. It takes the episodes from the source: your feed, or your posts.
2. It keeps only the chosen seasons, categories, post types and terms, and titles with your word.
3. It sorts them.
4. It skips the number you set in **Episodes to skip**.
5. It shows or hides the episodes you ticked.
6. It shows the first batch, and Load More adds the rest.

## Search and filter on the page (Pro)

Visitors can search your episodes in the player. With Pro, the search also looks inside show notes. Feed players can show a season and category menu, so visitors can filter the list themselves; it offers only the seasons and categories you allowed.

## If something doesn't show

- **The episode checklist is empty:** check that the feed URL or post settings are correct, then reload the editor.
- **You can't tick single episodes:** untick **Show All Episodes** first.
- **No seasons or categories to choose:** your feed doesn't include them.
- **A post doesn't appear in a post player:** the post needs an audio or video file. See [Build a player from your posts](/docs/display-player-from-wp-posts/).
