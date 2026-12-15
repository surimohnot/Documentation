---
title: "Shortcode Generator"
---

The Shortcode Generator lets you build a player in your dashboard, with a live preview, and then place it anywhere with one short code. When you change the player later, every page that uses it changes too.

[easy_tubecasting instance="1" url="https://www.youtube.com/watch?v=_PghSa5GAQI"]

## Why use it

- **You see what you get.** A live preview updates as you change each setting.
- **No attributes to remember.** You pick options from menus instead of typing them.
- **Change it once.** The shortcode points to your saved player. Edit the player in the generator, and every page that uses it updates.
- **Works everywhere.** The block editor, the classic editor, widgets and page builders all accept shortcodes.

## Create a player

1. In your dashboard, go to **Podcast Player > Shortcode**.
2. Click **Create New Shortcode**.
3. Paste your podcast feed URL.
4. Change the options you want. The preview on the right shows the result.
5. Click **Generate Shortcode**.
6. Click **Copy shortcode**.

Your shortcode looks like this:

```
[[showpodcastplayer instance="1"]]
```

The number is your player's ID. Each player you create gets its own number.

## Add it to a page

Paste the shortcode where you want the player:

- **Block editor:** add a **Shortcode** block and paste it in.
- **Classic editor:** paste it into the text.
- **Widgets:** add a **Shortcode** block or a text widget to a sidebar or footer, and paste it in.
- **Page builders:** use the builder's shortcode or text element.

## Edit a player

1. Go to **Podcast Player > Shortcode**.
2. Choose the player from **Select a Shortcode to Edit**.
3. Change the options.
4. Click **Update Shortcode**.

Every page that uses this shortcode shows the change. You don't need to edit the pages.

## Delete a player

1. Go to **Podcast Player > Shortcode** and choose the player.
2. Click **Delete Shortcode**, then confirm.

**Note:** Pages that still contain a deleted shortcode show nothing in its place. Remove the shortcode from those pages too.

## Options you can set

The generator has the same options as the block and the widget, grouped into **General Options**, **Customize Podcast Content**, **Subscription Button Links**, **Show/Hide Player Items**, **Podcast Player Styling** and **Sort & Filter Options**. See [Customize the player](/docs/15-customize-player-content-style-subscriptions-and-visibility/) for what each one does.
