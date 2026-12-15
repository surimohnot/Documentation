---
title: "Ask listeners for feedback"
---

Pro can ask listeners a simple question after they've listened for a while, such as "Are you enjoying this episode?" They answer with a thumbs up or down. Happy listeners can be sent on to rate your show; unhappy ones can tell you why.

## Turn on feedback

These steps use the block. The widget, Elementor and the Shortcode Generator have the same options, in the **User Feedback** section. To use the same feedback for every player of a podcast, set it in [Defaults](/docs/24-save-podcast-specific-defaults/).

1. Select your Podcast Player block and open **Allow User Feedback**.
2. Turn on **Enable User Feedback**.
3. Set **Show Form After Play Time (Seconds)**. The question appears only after the episode has played this long. 60 seconds is a good start.
4. Write your question in **Feedback Text**.
5. Write the thank-you message in **Positive Feedback Response**.
6. Optional: add a **Positive Feedback URL**, such as your show's page on Apple Podcasts, so happy listeners can leave a rating.
7. Write the reply for unhappy listeners in **Negative Feedback Response**.
8. Choose whether to **Show Negative Feedback Form**, so unhappy listeners can write what they didn't like.
9. Save or publish.

## Where the answers go

- **Thumbs up and down** are counted in [Player statistics](/docs/podcast-player-statistics/), as likes and dislikes for each episode. Statistics must be on.
- **Messages from the feedback form** are emailed to your site's admin email address (**Settings > General**).

**Note:** Feedback emails are sent by your WordPress site. If they don't arrive, check your spam folder, and consider an SMTP plugin so your site's emails are delivered reliably.

## With a shortcode

```
[[podcastplayer feed_url="https://example.com/feed.xml" feedback="yes" show_form_time="60" feedback_text="Are you enjoying this episode?" positive_url="https://podcasts.apple.com/podcast/id123456"]]
```

| Attribute | What it does | Default |
| --- | --- | --- |
| `feedback` | `yes` turns feedback on. | off |
| `show_form_time` | Seconds of listening before the question shows. | `60` |
| `feedback_text` | The question. | "Are you enjoying this episode?" |
| `positive_text` | The reply to a thumbs up. | "Thanks for your feedback." |
| `positive_url` | Where to send happy listeners. | none |
| `negative_text` | The reply to a thumbs down. | "Sorry you did not like it…" |
| `negative_form` | `yes` shows the form for unhappy listeners. | `yes` |
