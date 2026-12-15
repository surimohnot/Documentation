---
title: "Play an audio message"
---

Pro can play a short audio clip in your episodes, such as a sponsor message, a welcome note or a call to action. You choose when it plays, and how often.

## Add an audio message

These steps use the block. The widget, Elementor and the Shortcode Generator have the same options, in the **Dynamic Audio Message** section.

1. Select your Podcast Player block and open **Custom Audio Message**.
2. Paste the URL of the message's MP3 file. You can upload it to your Media Library and copy its URL from there.
3. Choose **When to start playing the audio message**: **Start of the Episode**, **End of the Episode** or **Custom Time**. For a custom time, such as a mid-roll break, enter it as hh:mm:ss, for example `00:12:30`.
4. Set the **Replay Frequency** (see below).
5. Enter the text visitors see while the message plays, for example "Your episode starts after this message."
6. Save or publish.

## How often it plays

The message always plays with the first episode a visitor plays. **Replay Frequency** sets how many episodes then play without it:

| Replay Frequency | What happens |
| --- | --- |
| `0` | The message plays with every episode. |
| `1` | It plays with every second episode. |
| `2` | Two episodes play without it, then it plays again. |

## With a shortcode

```
[[podcastplayer feed_url="https://example.com/feed.xml" audio_msg="https://example.com/sponsor.mp3" msg_start="start" play_freq="2" msg_text="Your episode starts after this message."]]
```

For a custom time, use `msg_start="custom"` and `msg_time="00:12:30"`.

## Good to know

- The message is added by the player on your website only. Podcast apps don't hear it.
- Keep the clip short. Listeners are more patient with a 15-second message than a 60-second one.
- Your host counts the episode play as usual; the message is a separate file.
