---
title: "Settings"
---

The settings page controls how Podcast Player works across your whole site: how often it checks your feeds, how it looks, and how it handles images and links. Most sites never need to change them.

[easy_tubecasting instance="1" url="https://youtu.be/GGjL5-T9x8E"]

To open it, go to **Podcast Player > Settings** in your dashboard. The settings are in four sections. Change what you need, then click **Save Options** at the bottom.

**Note:** If you change an update or image setting, update your podcasts afterwards so their stored data uses the new setting. See [Update your podcast's episodes](/docs/update-podcast-feeddata/).

## General

| Setting | What it does | Default |
| --- | --- | --- |
| **Podcast update interval** | How often, in minutes, the player checks your feeds for new episodes. | 720 (12 hours) |
| **Show helpful Pro Tips** | Shows occasional tips in the Podcast Player dashboard. Turn it off for a quieter dashboard. | On |

A shorter interval shows new episodes sooner but uses a little more server time. If you publish once a week, the default is fine; you can update a podcast by hand on release day.

## Design

| Setting | What it does | Default |
| --- | --- | --- |
| **Player icon set** | The style of the icons inside the player: Legacy, Tabler, Huge or Framework 7. | Tabler |
| **Show funding links** | Shows your "Support the show" links from the feed (Podcasting 2.0 funding) in the podcast details and the show notes. | On |
| **Show video first** | For episodes that have both video and audio, plays the video first. Visitors can still switch with Listen and Watch. | Off |

See [Video episodes](/docs/video-episodes/) for more about video.

## Optimization & Security

| Setting | What it does | Default |
| --- | --- | --- |
| **Image Optimization** | Saves podcast images in your Media Library, so the player can show smaller images that load faster. | On |
| **Add rel attributes to external links** | Adds `noopener`, `noreferrer` and `nofollow` to links in episode show notes. | Off |

Feed artwork is often very large. With **Image Optimization** on, the player shows a copy sized for the space, which makes your pages faster. Turn it off if you don't want podcast images in your Media Library.

## Advanced

Leave these as they are unless you have a problem, or our support team asks you to change one.

| Setting | When to change it | Default |
| --- | --- | --- |
| **Use WP-Cron for podcast updates** | Turn on if your feeds don't update on their own, because of your host, a cache or limits on background requests. | Off |
| **Check feed cache headers before updating** | Skips downloading a feed that hasn't changed. Turn off if a feed doesn't update correctly. | On |
| **Prefer HLS streams when available** | Plays the HLS stream when a feed offers one as an alternate file (Podcasting 2.0). | Off |
| **Enable AJAX page compatibility** | Turn on if your theme loads pages without a full browser refresh and players don't appear after you click a link. | Off |
| **Protect Podcast Data from Exposure** | Hides details such as feed and audio URLs from the page source where possible. | Off |
| **Episode date timezone** | Which timezone episode dates use: GMT/UTC, your website's timezone, or the timezone in the feed. | GMT/UTC |

**Note:** **Protect Podcast Data from Exposure** makes the URLs harder to find, but it can't make audio private. A visitor's browser still has to load the audio file to play it. If you turn it on and episodes stop playing, turn it off again; see [Play button doesn't work](/docs/players-play-button-is-not-working/).

## Pro settings

Podcast Player Pro adds its own settings to this page, such as the sticky player, statistics and transcripts. See [Pro settings](/docs/05-global-pro-settings/).
