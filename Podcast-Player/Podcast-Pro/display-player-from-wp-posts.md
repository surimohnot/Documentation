---
title: "Build a player from your posts"
---

If your episodes already live in your WordPress posts, Pro can build a player from them. Each post with an audio or video file becomes an episode in the player. You don't need a feed.

[easy_tubecasting instance="1" url="https://youtu.be/lHj5uQqgijw"]

## Which posts can be episodes

A post shows up as an episode when it has one of these:

- an audio or video file in its content, for example an Audio block or a Video block;
- an episode from Blubrry PowerPress or Seriously Simple Podcasting;
- an episode imported by Pro's [Feed Import](/docs/20-import-podcast-episodes/).

Posts without audio or video are skipped. The player uses each post's title, date, featured image and text.

## Build the player

These steps use the block. The widget, Elementor and the Shortcode Generator have the same options.

1. Add the **Podcast Player** block to a page.
2. In the settings on the right, set **Fetch Podcast Episodes** to **from Post**.
3. Choose the **Post Type**, for example **Posts**.
4. To use only some posts, choose a taxonomy in **Get items by Taxonomy**, for example **Categories**, and then the terms, for example **Episodes**.
5. Optional: add a **Podcast Title** and a **Cover Image** for the player's header.
6. Publish the page.

**Tip:** Put all your episode posts in one category, such as "Episodes". Then the player shows only those, and new episode posts appear in it by themselves.

## Choose and order the episodes

Open **Sort & Filter Options** to sort the posts by date or title, keep only posts with a word in the title, or tick exact posts to show or hide. See [Sort and filter episodes](/docs/17-sort-and-filter-episodes/).

## With a shortcode

```
[[podcastplayer fetch_method="post" post_type="post" taxonomy="category" terms="episodes"]]
```

See [Shortcode reference: post players](/docs/shortcode-from-posts/) for every attribute.

## If a post is missing

- Check that the post contains an audio or video file, and that it's published.
- Check the post type, taxonomy and terms in the player.
- Check **Sort & Filter Options**: a title filter or a ticked list may leave it out.
