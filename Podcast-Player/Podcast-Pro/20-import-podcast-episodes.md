---
title: "Import episodes as WordPress posts"
---

Pro can import your episodes as WordPress posts. Each episode gets its own page, with its title, show notes, image and a player. You can then edit each post like any other, and new episodes can import by themselves.

## Why import episodes

- **Each episode has its own page.** Share it, link to it, and let search engines find it.
- **Add to each episode.** Guest bios, links, transcripts, photos: anything you can put in a post.
- **It stays up to date.** New episodes can import automatically when your feed updates.

## Set up an import

1. Go to **Podcast Player > Toolkit** and open **Feed Import**.
2. Choose your podcast in **Select a Podcast to Import**, or paste its feed URL.
3. Click **Start Import Setup**.

The tool loads your episodes and the import settings.

## Choose the episodes

Open **Episodes to Import** and tick the episodes you want. If every episode is already imported, the tool says so.

## Post settings

| Setting | What it does |
| --- | --- |
| **Use the episode image from the feed as the post featured image** | Sets each post's featured image to the episode artwork. |
| **Post Type** | Import as posts, pages, or another post type on your site. |
| **Import categories or tags found in the podcast feed** | Brings your feed's categories or tags into WordPress. |
| **Also assign existing site taxonomies to every imported episode** | Adds every imported post to the categories or tags you choose, such as "Episodes". |
| **Post author for imported episodes** | The WordPress user shown as the author. |
| **Post status for imported episodes** | **Publish** to go live at once, or **Save as Draft** to check each post first. |

## Player settings

**Where should the single episode player appear?**

- **Show player before post content:** the player sits above the show notes.
- **Show player after post content:** the player sits below the show notes.
- **Manual (in content placement using editor block):** a Podcast Player block is added to each post's content, so you can move it where you like.
- **Do not display podcast audio player:** no player.

You can also choose the player style, a subscription menu, colours, and whether to hide the share and download links. Click **Show Advanced Player Options** to see them all.

**Note:** The placement applies to episodes imported after you save it. Changing it later doesn't move players already in imported posts.

## Import new episodes automatically

Under **Auto Import Options**, turn on **Import future episodes automatically when this feed updates**. Each time the player finds a new episode in your feed, it creates the post with your settings.

**Tip:** Set the post status to **Save as Draft** if you want to review each new episode post before it goes live.

## Import

Click **Save Settings & Import Episodes**. If you haven't ticked any episodes, the button reads **Save Import Settings** and saves your settings only.

## Manage imported episodes

1. Go to **Toolkit > Feed Import** and choose the podcast.
2. Open **Imported Episodes**. You see each imported episode and its post.
3. Tick episodes, then:

- **Update** refreshes the posts from your latest feed data.
- **Delete** deletes the posts from WordPress. Your feed isn't touched.

**Note:** **Update** rewrites the posts from your feed data. If you have added your own text to an imported post, check it after updating.

## Search engines

Pro adds podcast episode structured data (schema) to imported posts, so search engines can tell they are podcast episodes. It's on by default and is skipped when an SEO plugin already adds it. See [Pro settings](/docs/05-global-pro-settings/).

## Good to know

- Deleting a podcast from the **Podcast Player** home page also deletes its import settings and history. Your imported posts stay.
- Imported posts are normal WordPress posts. Your theme, SEO plugin and other plugins treat them like any other post.
