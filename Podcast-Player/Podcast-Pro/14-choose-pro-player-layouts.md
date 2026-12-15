---
title: "Pro player layouts"
---

Pro adds six list and grid styles to the three free ones. Lists suit a podcast page with many episodes; grids suit a page that should look like a catalogue of shows. To see every style with a real podcast, open the [live demo](https://easypodcastpro.com/pp-demo/).

## The styles

| Style | Shortcode value | Good for | Extra options |
| --- | --- | --- | --- |
| **List - Normal** | `lv1` | A full episode list with images and a short excerpt. | Image cropping, background, text colour |
| **List - Small** | `lv2` | A compact list with small images. | Image cropping, background, text colour |
| **List - Minimal** | `lv3` | A clean text list with a play button. | Play button, background, text colour |
| **List - Individual** | `lv4` | Each episode as its own small player. | Play button, background |
| **Grid - Normal** | `gv1` | Episodes as tiles, with images and an excerpt. | Image cropping, columns, background, text colour |
| **Grid - Cards** | `gv2` | Episodes as cards with large images. | Image cropping, columns, background |

The free styles stay available: **Default Player** (leave the value empty), **Modern Player** (`modern`) and **Catalogue (Legacy) Player** (`legacy`).

## Choose a style

1. Open your player: the block, the widget, Elementor or **Podcast Player > Shortcode**.
2. Open **Podcast Player Styling**.
3. Choose a style in **Podcast Player Display Style**.
4. Set the options that appear for that style (see below).
5. Save, and check the page on a phone and on a computer.

Options appear only when the chosen style supports them. For example, **Maximum Grid Columns** appears only for the grid styles.

## Style options

| Option | What it does |
| --- | --- |
| **Accent Color** | The colour of buttons, links and highlights. |
| **Player Background Color** | The player's background colour. |
| **Text Color Scheme** | **Dark Text** for light backgrounds, **Light Text** for dark backgrounds. |
| **Select Google Font** | A Google font for the player's text. Leave empty to use your theme's font. |
| **Thumbnail Cropping** | The shape of episode images: square (1:1), landscape (4:3 or 3:2), portrait (3:4 or 2:3), widescreen (16:9), or no cropping. |
| **Thumbnail Cropping Position** | Which part of the image to keep when it's cropped: top left, top centre, centre, bottom left or bottom centre. |
| **Maximum Grid Columns** | How many tiles sit side by side on wide screens, from 1 to 6. Narrow screens show fewer. |

**Note:** If you set a dark background, also set **Text Color Scheme** to **Light Text**, so the text stays readable.

## With a shortcode

```
[[podcastplayer feed_url="https://example.com/feed.xml" display_style="gv1" grid_columns="3" aspect_ratio="land1" crop_method="centercrop"]]
```

See [Shortcode reference: feed players](/docs/shortcode-from-feed-url/) for every style attribute.
