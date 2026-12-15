---
title: "Update your podcast's episodes"
---

Podcast Player saves a copy of your feed in your WordPress database, so your pages don't have to download the feed on every visit. It checks the feed again every 12 hours. This page shows how to update a podcast straight away, and how to change how often it checks.

[easy_tubecasting instance="1" url="https://youtu.be/r3hniqk6bRo"]

## Update a podcast now

Do this right after you publish a new episode, or after you change something in your feed.

1. In your dashboard, go to **Podcast Player**.
2. Under **Your Podcasts**, find your podcast.
3. Click **Update**.

The player downloads your feed again. Every player that shows this podcast now has the new episodes.

**Note:** If your site uses a caching plugin or a CDN, clear its cache too. Otherwise visitors may see the old page for a while.

## Change how often it checks

1. Go to **Podcast Player > Settings**.
2. In **Podcast update interval**, enter the number of minutes between checks.
3. Click **Save Options**.

| If you publish | A good interval |
| --- | --- |
| Once a week or less | 720 minutes (the default) or 1440 (once a day) |
| A few times a week | 360 minutes (every 6 hours) |
| Every day | 180 minutes (every 3 hours) |

Whatever you choose, you can still click **Update** on release day.

## Start fresh

If a podcast shows wrong or old details and **Update** doesn't fix it, delete its stored copy:

1. Go to **Podcast Player**.
2. Find your podcast and click **Delete**.
3. Confirm.

This deletes only the stored copy in WordPress, not your podcast or your players. The next time someone opens a page with the player, it downloads the feed again.

**Note:** With Pro, deleting a podcast also deletes Pro data stored with it, such as local edits and import history. Use **Update** first, and **Delete** only when Update doesn't help.

The free plugin also has the same **Update Podcast** and **Delete Podcast** buttons under **Podcast Player > Toolkit**.

## Still not updating?

See [Podcast Player isn't showing new episodes](/docs/podcast-player-not-getting-updated/).
