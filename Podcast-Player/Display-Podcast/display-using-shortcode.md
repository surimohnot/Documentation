---
title: "Shortcode"
---

A shortcode puts the player anywhere that accepts text: posts, pages, widgets, page builders and theme templates. You type the settings yourself, as attributes.

**Note:** The [Shortcode Generator](/docs/shortcode-generator/) builds the shortcode for you, with a live preview. Use it unless you want to write the attributes by hand.

[easy_tubecasting instance="1" url="https://youtu.be/MmNzWXkH5ro"]

## The basic shortcode

Paste this where you want the player, and put your own feed URL between the quotes:

```
[[podcastplayer feed_url="https://example.com/feed.xml"]]
```

That's all you need. Every other attribute is optional.

## Where you can use it

- **Block editor:** add a **Shortcode** block and paste it in.
- **Classic editor:** paste it into the text.
- **Widgets:** use a **Shortcode** block or a text widget.
- **Page builders:** use the builder's shortcode or text element.
- **Theme templates:** use the WordPress function `do_shortcode()`.

## Add attributes

Add attributes inside the brackets, separated by spaces. Each one is a name, an equals sign and a value in straight quotes.

[easy_tubecasting instance="1" url="https://youtu.be/y2o32-6h0x0"]

Use the Modern style:

```
[[podcastplayer feed_url="https://example.com/feed.xml" display_style="modern"]]
```

Hide the search box and set your brand colour:

```
[[podcastplayer feed_url="https://example.com/feed.xml" hide_search="true" accent_color="#e4572e"]]
```

Add Apple Podcasts and Spotify buttons:

```
[[podcastplayer feed_url="https://example.com/feed.xml" apple_sub="https://podcasts.apple.com/podcast/id123456" spotify_sub="https://open.spotify.com/show/abc123"]]
```

Show five episodes, oldest first:

```
[[podcastplayer feed_url="https://example.com/feed.xml" number="5" sortby="sort_date_asc"]]
```

**Note:** If you paste a shortcode from a web page or a document, check that the quotes are straight (") and not curly (“ ”). Curly quotes stop the shortcode from working.

## All attributes

### Content

| Attribute | What it does | Default |
| --- | --- | --- |
| `feed_url` | Your podcast feed URL. Required. | none |
| `number` | How many episodes show at first, and how many more each Load More click adds. | `10` |
| `offset` | Skip this many episodes from the start of the list. | `0` |
| `cover_image_url` | Use this image instead of the cover from your feed. | none |
| `teaser_text` | The text under each episode: leave empty for a short excerpt, `full` for the full show notes, `none` for no text. | excerpt |
| `excerpt_length` | How long the excerpt is. | `25` |
| `excerpt_unit` | Leave empty to count words, or use `char` to count characters. | words |
| `no_scroll` | `true` shows the first episodes in full, without a scroll box. | off |

### Style

| Attribute | What it does | Default |
| --- | --- | --- |
| `display_style` | Leave empty for the Default style, or use `modern` or `legacy` (Catalogue). | Default |
| `accent_color` | Your accent colour as a hex code, such as `#e4572e`. | the plugin's colour |

Pro adds more styles and colour options. See [Shortcode reference for Pro: feed players](/docs/shortcode-from-feed-url/).

### Show or hide parts of the player

Set any of these to `true`.

| Attribute | What it does |
| --- | --- |
| `header_default` | Open the podcast header (cover and description) by default. |
| `list_default` | Show the episode list by default in the small player. |
| `hide_header` | Hide the whole podcast header. |
| `hide_cover` | Hide the podcast cover image. |
| `hide_title` | Hide the podcast title. |
| `hide_description` | Hide the podcast description. |
| `hide_subscribe` | Hide the subscribe buttons. |
| `hide_search` | Hide the episode search box. |
| `hide_author` | Hide the episode author. |
| `hide_content` | Hide the episode text (show notes). |
| `hide_loadmore` | Hide the Load More button. |
| `hide_download` | Hide the download link. |
| `hide_social` | Hide the share links. |
| `hide_featured` | Hide episode images. |
| `hide_funding` | Hide the "Support the show" funding link. |
| `video_first` | For episodes with both video and audio, play the video first. |

### Order and filter

| Attribute | What it does | Default |
| --- | --- | --- |
| `sortby` | Episode order. `sort_date_desc` newest first, `sort_date_asc` oldest first, `sort_title_asc` A to Z, `sort_title_desc` Z to A, `no_sort` feed order, `reverse_sort` feed order reversed. | `sort_date_desc` |
| `filterby` | Show only episodes whose title contains this text. | none |
| `autoplay` | What plays when an episode ends. Leave empty to play the next one in the list, `reverse` to go the other way, `disable` to stop. | next in list |

### Subscribe buttons

Put the link to your show in each app you use. Leave out the ones you don't need.

| Attribute | App |
| --- | --- |
| `apple_sub` | Apple Podcasts |
| `spotify_sub` | Spotify |
| `amazon_sub` | Amazon Music |
| `youtube_sub` | YouTube |
| `pocketcasts_sub` | Pocket Casts |
| `overcast_sub` | Overcast |
| `castbox_sub` | Castbox |
| `castro_sub` | Castro |
| `iheart_sub` | iHeartRadio |
| `podcastaddict_sub` | Podcast Addict |
| `podchaser_sub` | Podchaser |
| `podbean_sub` | Podbean |
| `playerfm_sub` | Player FM |
| `tunein_sub` | TuneIn |
| `soundcloud_sub` | SoundCloud |
| `radiopublic_sub` | RadioPublic |
| `bullhorn_sub` | Bullhorn |
| `breaker_sub` | Breaker |
| `stitcher_sub` | Stitcher |
| `google_sub` | Google Podcasts |

**Note:** Some of these apps, such as Google Podcasts and Stitcher, have closed. Their attributes still work, but there's no reason to add them.

To show many buttons neatly, you can build them as a WordPress menu instead:

| Attribute | What it does | Default |
| --- | --- | --- |
| `podcast_menu` | The name, ID or slug of a WordPress menu of subscribe links. | none |
| `main_menu_items` | How many links show as buttons; the rest go into a "more" menu. | `0` |
