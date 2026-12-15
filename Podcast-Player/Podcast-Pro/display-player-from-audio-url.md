---
title: "Play a single audio or video file"
---

Sometimes you want a player for one file: a trailer, a bonus clip or a single interview. Pro can play any audio or video file from its URL, without a feed.

[easy_tubecasting instance="1" url="https://youtu.be/VOAuVq_NE8s"]

## Add a single-file player

These steps use the block. The widget, Elementor and the Shortcode Generator have the same options.

1. Add the **Podcast Player** block to a post or page.
2. In the settings on the right, set **Fetch Podcast Episodes** to **from Audio/Video URL**.
3. Paste the file's URL, for example an MP3 or MP4 address.
4. Add an **Episode Title**.
5. Optional: add a **Podcast episode link for social sharing**, the page people share when they use the share buttons.
6. Optional: add a cover image, choose a style, and hide the download or share links.
7. Publish the page.

## Which files work

- Audio files such as MP3, M4A and OGG.
- Video files such as MP4, and HLS streams.
- Files in your Media Library, at your podcast host, or anywhere else with a public URL.

**Note:** If your site uses `https://`, the file must use `https://` too. Browsers block `http://` files on secure pages.

## With a shortcode

```
[[podcastplayer fetch_method="link" mediasrc="https://example.com/bonus.mp3" episodetitle="Bonus: behind the scenes"]]
```

See [Shortcode reference: single file players](/docs/shortcode-from-audio/) for every attribute.

## What's different from a feed player

A single file has no list, so search, Load More, sorting and show notes don't apply. You can still choose the style, colours and cover image, and add an [audio message](/docs/play-an-audio-message/).
