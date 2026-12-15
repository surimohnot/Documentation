---
title: "Podcast Player isn't showing new episodes"
---

You published a new episode, but it isn't in the player yet. This is usually about timing or caching. Work through these steps in order.

## 1. Check the episode is in your feed

Open your feed URL in your browser and look for the new episode's title. If it isn't there, your podcast host hasn't published it to the feed yet. Some hosts take a few minutes.

## 2. Update the podcast

The player checks your feed every 12 hours. To get the new episode now:

1. Go to **Podcast Player** in your dashboard.
2. Click **Update** next to your podcast.

## 3. Clear your caches

Caching plugins and CDNs keep a saved copy of your pages, so visitors may see the old player for a while. After updating, clear:

- your caching plugin's cache (for example WP Rocket, LiteSpeed Cache or W3 Total Cache);
- your CDN's cache, if you use one (for example Cloudflare);
- your host's server cache, if it has one.

Then reload the page.

## 4. Check automatic updates

If new episodes never appear on their own, WordPress may not be running the player's background updates. This happens on some hosts, and on sites with few visitors.

1. Go to **Podcast Player > Settings**.
2. In **Advanced**, turn on **Use WP-Cron for podcast updates**.
3. If a feed still doesn't update, also turn off **Check feed cache headers before updating**.
4. Click **Save Options**, then update the podcast once.

You can also shorten the **Podcast update interval**. See [Update your podcast's episodes](/docs/update-podcast-feeddata/).

## 5. Start fresh

If the podcast still shows old details, delete its stored copy:

1. Go to **Podcast Player**.
2. Click **Delete** next to the podcast and confirm.
3. Open a page with the player. It downloads your feed again.

**Note:** With Pro, deleting a podcast also deletes its local edits and import history. Try the steps above first.

## 6. Did you move hosts?

If you moved your podcast to a new host, the player may still read the old feed. Give it your new feed URL. See [Manage your podcasts](/docs/manage-your-podcasts/).

## Still stuck?

Contact us with your feed URL and the address of the page with the player.
