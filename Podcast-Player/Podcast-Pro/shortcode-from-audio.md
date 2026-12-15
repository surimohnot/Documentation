---
title: "Shortcode reference: single file players"
---

With Pro, a shortcode can play a single audio or video file from its URL. This page lists the attributes for this kind of player.

**Note:** The [Shortcode Generator](/docs/shortcode-generator/) builds shortcodes for you, with a live preview. Choose **From Audio/Video Link** as the source.

## Example

```
[[podcastplayer fetch_method="link" mediasrc="https://example.com/trailer.mp3" episodetitle="Listen to our trailer" episodelink="https://example.com/trailer/"]]
```

## The file

| Attribute | What it does | Default |
| --- | --- | --- |
| `fetch_method` | Must be `link`. | `feed` |
| `mediasrc` | The URL of the audio or video file. Required. | none |
| `episodetitle` | The title shown in the player. | none |
| `episodelink` | The page people share with the share buttons. | none |
| `cover_image_url` | An image for the player. | none |

## Show and hide

| Attribute | What it does |
| --- | --- |
| `hide_download` | `true` hides the download link. |
| `hide_social` | `true` hides the share links. |

Search, Load More, show notes and sorting don't apply to a single file, so they're always hidden.

## Style

`display_style`, `accent_color`, `bgcolor`, `txtcolor` and `font_family` work as in a feed player. See [Shortcode reference: feed players](/docs/shortcode-from-feed-url/).

## Audio message

You can add an audio message, such as a sponsor note, with `audio_msg`, `msg_start`, `msg_time` and `msg_text`. See [Play an audio message](/docs/play-an-audio-message/).

See [Play a single audio or video file](/docs/display-player-from-audio-url/) for the step-by-step guide.
