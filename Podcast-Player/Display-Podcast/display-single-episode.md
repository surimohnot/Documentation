---
title: "Display a single episode"
---

Want to feature one episode, for example on a blog post about it? The free plugin can do this with its title filter: the player shows only the episode whose title matches the text you give.

[easy_tubecasting instance="1" url="https://youtu.be/6ZSNrxetHu0"]

## How it works

The player has a setting called **Only show episodes whose title contains**. Type a word or phrase from the episode's title, and the player shows only episodes that contain it. Pick text that is unique to one episode, such as its number ("Episode 42") or a guest's name.

**Note:** The match isn't case-sensitive, but it is exact text. "Ep 42" won't match "Episode 42".

## With the block

1. Add the **Podcast Player** block and paste your feed URL.
2. In the settings panel on the right, open **Sort & Filter Options**.
3. In **Show episodes only if title contains following**, type text from the episode's title.
4. Publish or update the page.

## With a shortcode

Add `filterby` to your shortcode with text from the episode's title:

```
[[podcastplayer feed_url="https://example.com/feed.xml" filterby="Episode 42"]]
```

To make the player smaller, you can also hide the parts you don't need:

```
[[podcastplayer feed_url="https://example.com/feed.xml" filterby="Episode 42" hide_search="true" hide_loadmore="true"]]
```

## With the widget or Elementor

Open **Sort & Filter Options** and type the text in **Only show episodes whose title contains**. Then save or publish.

## Want more control?

Podcast Player Pro lets you pick exact episodes from a checklist, and can play a single audio file from its URL. See [Sort and filter episodes](/docs/17-sort-and-filter-episodes/) and [Play a single audio or video file](/docs/display-player-from-audio-url/).
