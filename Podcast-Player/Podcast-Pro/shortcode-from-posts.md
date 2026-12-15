---
title: "Shortcode reference: post players"
---

With Pro, a shortcode can build a player from your own posts instead of a feed. Each post that contains audio or video becomes an episode. This page lists the attributes for this kind of player.

**Note:** The [Shortcode Generator](/docs/shortcode-generator/) builds shortcodes for you, with a live preview. Choose **From Posts** as the source.

## Example

Show the posts in the "episodes" category, newest first:

```
[[podcastplayer fetch_method="post" post_type="post" taxonomy="category" terms="episodes" podtitle="The Example Show"]]
```

## Choose the posts

| Attribute | What it does | Default |
| --- | --- | --- |
| `fetch_method` | Must be `post`. | `feed` |
| `post_type` | The post type to use, such as `post`, `page` or a custom post type. | `post` |
| `taxonomy` | A taxonomy to filter by, such as `category` or `post_tag`. | none |
| `terms` | The slugs of the terms in that taxonomy, separated by commas. | none |
| `elist` | Show only these posts, by post ID, separated by commas. | none |
| `filterby` | Show only posts whose title contains this text. | none |
| `sortby` | Order: `sort_date_desc`, `sort_date_asc`, `sort_title_asc` or `sort_title_desc`. | `sort_date_desc` |
| `number` | How many show at first, and how many Load More adds. | `10` |
| `offset` | Skip this many posts from the start. | `0` |

To find a term's slug, go to **Posts > Categories** (or the page for your taxonomy) and look at the **Slug** column.

## The player's header

| Attribute | What it does |
| --- | --- |
| `podtitle` | The title shown in the player's header. |
| `cover_image_url` | The image shown in the header. |

## Everything else

These attributes work the same as in a feed player:

- **Show and hide:** `hide_header`, `hide_search`, `hide_download`, `hide_social` and the other `hide_` attributes. See [Shortcode](/docs/display-using-shortcode/).
- **Subscribe buttons:** `apple_sub`, `spotify_sub` and the others, or `podcast_menu`.
- **Style:** `display_style`, `accent_color`, `bgcolor`, `txtcolor`, `font_family`, `aspect_ratio`, `crop_method`, `grid_columns`. See [Shortcode reference: feed players](/docs/shortcode-from-feed-url/).
- **Audio message and feedback:** see [Shortcode reference: feed players](/docs/shortcode-from-feed-url/).

Seasons, categories and episode numbers (`seasons`, `categories`, `episodes`) come from a feed, so they don't apply here. Use `taxonomy` and `terms` instead.

See [Build a player from your posts](/docs/display-player-from-wp-posts/) for which posts count as episodes.
