---
title: "Podcast Player isn't showing"
---

The page shows a blank space, or nothing at all, where the player should be. Here's how to find out why.

## 1. Check the feed URL

Open the feed URL from your player in a browser. You should see a page of code-like text (XML). If you see an error, a login page or a normal web page, the URL is wrong. See [Find your podcast feed URL](/docs/podcast-feed-url/).

## 2. Check the shortcode

If you used a shortcode:

- Check that it starts with `[podcastplayer` or `[showpodcastplayer`.
- Check that the quotes are straight (") and not curly (“ ”). Curly quotes appear when you copy from some web pages and word processors.
- If you used the Shortcode Generator, check that the player still exists in **Podcast Player > Shortcode**.

## 3. Look for a JavaScript error

The player needs JavaScript. An error from another plugin or your theme can stop it from showing.

1. On the page, right-click and choose **Inspect** (or press **F12**).
2. Click the **Console** tab, then reload the page.
3. Look for red error messages. They often name the plugin or file that caused them.

To confirm, turn off other plugins one at a time, or try a default theme, and reload. A staging copy of your site is the safest place to do this.

## 4. Check your optimization plugin

Plugins that combine, delay or "defer" JavaScript can break the player. In your optimization or caching plugin, exclude Podcast Player's scripts (files with `podcast-player` in their path) from these features, clear the cache and reload.

## 5. Pages that load without a refresh

Some themes load new pages without a full browser refresh. If the player shows only after you reload the page, go to **Podcast Player > Settings** and turn on **Enable AJAX page compatibility** in **Advanced**.

## Still stuck?

Contact us with the address of the page where the player should be. We'll take a look.
