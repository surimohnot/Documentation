---
title: "Pro settings"
---

Pro adds a few settings to **Podcast Player > Settings**. They apply to every player on your site. The defaults suit most sites, so you only need this page if you want to change something.

To open them, go to **Podcast Player > Settings**. Change what you need, then click **Save Options**.

## General

| Setting | What it does | Default |
| --- | --- | --- |
| **Keep Player Visible While Scrolling** | When a playing player scrolls out of view, it moves to the bottom of the screen as a sticky player, so visitors keep the controls. Works with the Default and Catalogue styles. | On |
| **Show Last Played Episode in Bottom Sticky Player** | Remembers the episode a visitor was playing, with a cookie, and shows it in the sticky player on their next page or visit. | Off |
| **Collect Podcast Player Stats (Beta)** | Records plays, searches and feedback, for the [Player statistics](/docs/podcast-player-statistics/). | On |
| **Show Episode Transcripts (Beta)** | Shows transcripts for episodes that have them in your feed. See [Show episode transcripts](/docs/31-show-episode-transcripts/). | Off |

**Note:** **Show Last Played Episode** stores a cookie in the visitor's browser. If your site asks visitors for cookie consent, list this cookie in your cookie notice.

## Optimization & Security

| Setting | What it does | Default |
| --- | --- | --- |
| **Podcast episode schema (SEO)** | Adds PodcastEpisode structured data to imported episode posts, so search engines know each page is a podcast episode. | On |

The schema is skipped automatically when an SEO or podcast plugin, such as Yoast SEO, Rank Math or Seriously Simple Podcasting, already adds episode schema. So you won't get it twice.

## Advanced

| Setting | What it does | Default |
| --- | --- | --- |
| **Episode play statistics threshold** | How many seconds an episode must play before it counts as a play in the statistics. | 10 |

## The free settings

The settings from the free plugin are on the same page: the update interval, image optimization, the icon set and the advanced options. See [Settings](/docs/player-admin-settings/).

**Note:** If your site uses a caching plugin, clear its cache after you change these settings, so visitors get the new behaviour.
