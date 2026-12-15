---
title: "Play button doesn't work"
---

You click Play, and nothing happens. Here are the usual causes, from most to least common, and how to fix each one.

## 1. The audio file doesn't load

Check the file itself first.

1. Open your podcast feed in your browser and find the episode.
2. Copy the address of its audio file. It's in the `enclosure` tag, and usually ends in `.mp3` or `.m4a`.
3. Paste it into a new browser tab.

If the file doesn't play there either, the problem is at your podcast host. The file may have moved, or it may not be public. Ask your host.

## 2. The file uses http on an https site

If your site's address starts with `https://` and the audio file's address starts with `http://`, browsers block the file. This is called "mixed content".

**Fix:** In your host's settings, make sure your feed uses `https://` links for audio files. Most hosts do this by default. Then [update your podcast](/docs/update-podcast-feeddata/).

## 3. Another plugin or your theme has a JavaScript error

The player needs JavaScript. An error in another plugin can stop it from working.

1. On the page with the player, right-click and choose **Inspect** (or press **F12**).
2. Click the **Console** tab.
3. Reload the page and click Play again.
4. Look for red error messages. They often name the plugin or file that caused them.

To confirm, turn off other plugins one at a time, or try a default theme, and test again. A staging copy of your site is the safest place to do this.

## 4. A setting or security tool blocks the player's requests

The player asks your site for episode details while it runs. Some setups block those requests.

- **Protect Podcast Data from Exposure:** go to **Podcast Player > Settings**. If this setting is on, turn it off, save and test again.
- **Security plugins and firewalls:** some block requests to `admin-ajax.php`. Check your security plugin's log, or ask your host.

## Still not working?

Contact us with the address of the page that has the problem. We'll take a look.
