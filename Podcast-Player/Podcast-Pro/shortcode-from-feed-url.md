---
title: "Shortcode reference: feed players"
---

This page lists the shortcode attributes Pro adds to a player that shows your podcast feed. Every attribute from the free plugin still works; see [Shortcode](/docs/display-using-shortcode/) for those.

**Note:** The [Shortcode Generator](/docs/shortcode-generator/) builds shortcodes for you, with a live preview, and supports every option on this page.

## Example

```
[[podcastplayer feed_url="https://example.com/feed.xml" display_style="gv1" grid_columns="3" bgcolor="#1d1b26" txtcolor="ltext" seasons="2"]]
```

## Source

| Attribute | What it does | Default |
| --- | --- | --- |
| `feed_url` | Your podcast feed URL. | none |
| `fetch_method` | Where episodes come from: `feed`, `post` or `link`. For a feed player, leave it out. | `feed` |

## Layout and style

| Attribute | What it does | Default |
| --- | --- | --- |
| `display_style` | `lv1` List - Normal, `lv2` List - Small, `lv3` List - Minimal, `lv4` List - Individual, `gv1` Grid - Normal, `gv2` Grid - Cards. The free values `modern` and `legacy` still work; leave empty for Default. | Default |
| `grid_columns` | Tiles side by side in grid styles, from `1` to `6`. | `3` |
| `bgcolor` | Background colour as a hex code, such as `#1d1b26`. | none |
| `txtcolor` | `ltext` for light text on a dark background. Leave empty for dark text. | dark text |
| `font_family` | The name of a Google font, such as `Roboto`. | your theme's font |
| `aspect_ratio` | Image shape: `squr` 1:1, `land1` 4:3, `land2` 3:2, `port1` 3:4, `port2` 2:3, `wdscrn` 16:9. | `squr` |
| `crop_method` | Which part of the image to keep: `topleftcrop`, `topcentercrop`, `centercrop`, `bottomleftcrop`, `bottomcentercrop`. | `centercrop` |

See [Pro player layouts](/docs/14-choose-pro-player-layouts/) for which options each style supports.

## Choose episodes

| Attribute | What it does | Example |
| --- | --- | --- |
| `seasons` | Show only these seasons. | `seasons="1,2"` |
| `categories` | Show only episodes in these categories from your feed. | `categories="Interviews"` |
| `episodes` | Show only these episode numbers. With seasons, write season-episode. | `episodes="2-6,2-7"` |
| `elist` | Show only these episodes, by the IDs the player stores. Easiest to set with the Shortcode Generator. | set in the generator |

See [Sort and filter episodes](/docs/17-sort-and-filter-episodes/).

## Audio message

| Attribute | What it does | Default |
| --- | --- | --- |
| `audio_msg` | URL of an MP3 to play with your episodes. | none |
| `msg_start` | When it plays: `start`, `end` or `custom`. | `start` |
| `msg_time` | For `custom`: the time to play it, as hh:mm:ss. | none |
| `play_freq` | Episodes that play without the message before it plays again. `0` plays it every time. | `0` |
| `msg_text` | Text shown while the message plays. | "Episode will play after this message." |

See [Play an audio message](/docs/play-an-audio-message/).

## Feedback

| Attribute | What it does | Default |
| --- | --- | --- |
| `feedback` | `yes` asks listeners for feedback. | off |
| `show_form_time` | Seconds of listening before the question shows. | `60` |
| `feedback_text` | The question. | "Are you enjoying this episode?" |
| `positive_text` | The reply to a thumbs up. | "Thanks for your feedback." |
| `positive_url` | Where to send happy listeners, such as your Apple Podcasts page. | none |
| `negative_text` | The reply to a thumbs down. | "Sorry you did not like it…" |
| `negative_form` | `yes` shows a form for unhappy listeners. | `yes` |

See [Ask listeners for feedback](/docs/29-collect-user-feedback/).
