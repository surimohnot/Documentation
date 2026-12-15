---
title: "Troubleshooting Pro"
---

Something in Pro not working as you expect? Find your problem below. Most have a quick fix.

## Pro tools are missing

You don't see **Feed Import**, **Defaults** and the other Pro tools in the Toolkit, or the Pro styles.

1. Go to **Plugins** and check that both **Podcast Player** and **Podcast Player Pro** are active.
2. If Pro shows a notice about the free plugin's version, update **Podcast Player** first.
3. Reload the **Podcast Player** page.

## License won't activate

See [Activate or deactivate your license](/docs/02-activate-or-deactivate-license/). It lists each error message and what to do.

## A new episode is missing

1. Check that the episode is in your feed: open the feed URL in your browser and look for its title.
2. Go to **Podcast Player** and click **Update** next to the podcast.
3. Clear your caching plugin's cache, and your CDN's if you use one.

See [Podcast Player isn't showing new episodes](/docs/podcast-player-not-getting-updated/) for more.

## A player built from posts is empty

- Check that the posts contain an audio or video file, and that they're published.
- Check the post type, taxonomy and terms in the player.
- Check **Sort & Filter Options** for a title filter or a ticked list that leaves posts out.

See [Build a player from your posts](/docs/display-player-from-wp-posts/).

## A single-file player doesn't play

- Open the file's URL in your browser. If it doesn't play there, the URL is wrong or the file isn't public.
- If your site uses `https://`, the file must use `https://` too.

## Imported posts have no player

1. Go to **Toolkit > Feed Import** and choose the podcast.
2. Check **Where should the single episode player appear?** If it's **Do not display podcast audio player**, choose another option.
3. The placement applies only to episodes imported after you save it. For posts imported before, open **Imported Episodes**, tick them and click **Update**.
4. If you chose **Manual**, check that the Podcast Player block is still in the post. It may have been deleted while editing.

## Statistics are empty

1. Check that **Collect Podcast Player Stats (Beta)** is on in **Podcast Player > Settings**.
2. Check **Episode play statistics threshold**. A play counts only after that many seconds.
3. Play an episode on your site past the threshold, then reload the stats page.

Statistics count plays on your website only, not in podcast apps.

## Transcripts don't show

See [Show episode transcripts](/docs/31-show-episode-transcripts/). Most often, the transcripts aren't in the feed yet, or the podcast needs an update after you turn transcripts on.

## The sticky player doesn't appear

- Check that you saved it in **Toolkit > Sticky Player**, with a valid source.
- Clear your caching plugin's cache.
- Check on a page without other bottom bars, such as cookie banners, which may cover it.

## Still stuck?

Contact us with the address of the page that has the problem, and what you expected to see. We'll help you find the cause.
