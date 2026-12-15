---
title: "Find your podcast feed URL"
---

Your podcast feed URL is the web address of your podcast's RSS feed. The feed lists all your episodes: titles, show notes, dates, artwork and the links to your audio or video files. Podcast Player needs this URL to show your episodes.

## Why the feed matters

The feed is the single source for your podcast. Apple Podcasts, Spotify and other apps read it to list your episodes. Podcast Player reads the same feed. When you publish a new episode at your host, it is added to the feed, and the player picks it up.

## Where to find your feed URL

Every podcast host shows your feed URL in your account. It is usually under **Settings**, **Distribution** or **Directories**, and named **RSS feed**.

| Where your podcast lives | Where to look |
| --- | --- |
| A podcast host (Buzzsprout, Libsyn, Podbean, Transistor, Captivate and others) | Your host's dashboard, usually under Settings or Distribution. |
| Spotify for Creators | **Settings > Availability**, if you turned on RSS distribution. |
| Apple Podcasts Connect | Your show's details, if you submitted the show by RSS feed. |
| A WordPress podcasting plugin | The plugin's feed settings on your own site. |

**Note:** The link to your show on Apple Podcasts or Spotify is not your feed URL. Those pages show your podcast; the feed lives at your host.

## Can't find it?

If you don't know where your podcast is hosted, look it up by name with a feed finder. Two free ones:

- [GetRSSFeed](https://getrssfeed.com/)
- [Castos Feed Finder](https://castos.com/tools/find-podcast-rss-feed/)

## What a feed URL looks like

Feed URLs often end in `/feed/`, `.rss` or `.xml`. A few examples:

- `https://feeds.buzzsprout.com/123456.rss`
- `https://anchor.fm/s/abcd1234/podcast/rss`
- `https://example.com/feed/podcast/`

If you open the URL in your browser and see a page of code-like text (XML), that's normal. It means you have the right link.

## Check that your feed works

If the player shows an error, check the feed with a validator:

- [Cast Feed Validator](https://www.castfeedvalidator.com/)
- [RSS Board Validator](https://www.rssboard.org/rss-validator/)

The feed must be public. A private or members-only feed that needs a login can't be read by the player.

## Common questions

### I pasted a link and the player shows an error

The link is probably a web page, not the feed. Get the feed URL from your host and try again.

### My feed opens a page full of code. Is it broken?

No. Feeds are written in XML, which looks like code in a browser. That's the right link.

### I moved my podcast to a new host

Your old host usually redirects the old feed to the new one, and the player notices. You can also give the player your new feed URL so your existing players keep working. See [Manage your podcasts](/docs/manage-your-podcasts/).

## What's next

Add your first player with the [Podcast Player block](/docs/podcast-player-block/), the [Shortcode Generator](/docs/shortcode-generator/), the [widget](/docs/display-using-widget/) or [Elementor](/docs/display-using-elementor/).
