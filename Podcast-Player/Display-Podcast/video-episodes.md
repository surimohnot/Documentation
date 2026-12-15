---
title: "Video episodes"
---

If your podcast has video episodes, Podcast Player plays them as video. Audio and video episodes can sit in the same player, and each one plays the right way. This is part of the free plugin.

## What plays as video

An episode plays as video when your feed gives it:

- an MP4 video file, or
- an HLS stream (a `.m3u8` address).

You don't need to set anything up. If your feed has video, the player shows it.

## What visitors see

Before Play, visitors see the episode artwork, a large Play button and the episode's length. While the video plays, the controls sit over its bottom edge:

- Play and pause.
- Back 10 seconds and forward 30 seconds.
- A seek bar.
- Playback speed.
- Mute.
- Picture-in-picture, where the browser supports it.
- Fullscreen.

In the Default, Modern and Catalogue styles, the video shows above the player while it plays. In Pro's list and grid styles, Play opens the video in a window.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `k` or Space | Play or pause |
| `j` | Back 10 seconds |
| `l` | Forward 30 seconds |
| `f` | Fullscreen |
| `c` | Captions on or off (Pro) |
| `m` | Mute |

## Episodes with both video and audio

Some feeds offer an episode as both a video file and an audio file. This uses the Podcasting 2.0 "alternate enclosure" tag, which your host adds for you if it supports it. For these episodes, two buttons next to the episode title let visitors switch between **Listen** and **Watch**. The player keeps their place when they switch.

Which one plays first is up to you:

1. Go to **Podcast Player > Settings**.
2. In the **Design** section, turn **Show video first** on or off.
3. Save the settings.

When it's off (the default), the main file in your feed plays first. You can also change this for one player: in the block, use **Show Video First (Episodes with Video and Audio)**, or add `video_first="true"` to a shortcode.

## Things to know

- The player plays the files your feed provides. It doesn't turn video into audio.
- Your host still counts plays, because the player plays the exact file in your feed.
- With Pro, episodes that have a timed transcript can show captions on the video. See [Show episode transcripts](/docs/31-show-episode-transcripts/).
