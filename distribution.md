# Distribution Guide

Per-platform guidance for adapting and publishing content.

## Platforms

### LinkedIn

- **Tone:** Professional but conversational. First-person lessons and insights land well.
- **Format:** Text posts (up to 3,000 chars), articles for long-form, document carousels for visual walkthroughs.
- **Tips:** Strong opening line (hook before the "see more" fold). Use line breaks liberally. End with a question or call to action.
- **Hashtags:** 3-5 relevant ones <!-- CUSTOMIZE: add your niche hashtags -->

### X / Twitter

- **Tone:** Concise, punchy, opinionated.
- **Format:** Single tweets (280 chars) or threads for deeper topics.
- **Tips:** Lead with the strongest insight. Threads should each tweet stand alone. Number threads (1/N). Quote-tweet your own thread starter for visibility.
- **Hashtags:** 1-2 max, or none.

### Mastodon

- **Tone:** Similar to Twitter but more community-oriented. Less self-promotional.
- **Format:** Posts up to 500 chars (varies by instance). Threads for longer content.
- **Tips:** Use CamelCase hashtags for accessibility. Add alt text to images. Use content warnings if the topic is contentious.

### Facebook

- **Tone:** Casual, explanatory. Good for reaching a broader or less technical audience.
- **Format:** Text posts, link shares with commentary, short video.
- **Tips:** Native content performs better than bare links. Add personal context around shared links.

### Blog / RSS

- **Tone:** Full long-form. Technical depth, code examples, screenshots.
- **Format:** Markdown -> static site (or platform of choice).
- **Tips:** This is your canonical source. Other platforms link back here. Structure with clear headings for skimmability.

### Email Newsletter

- **Tone:** Direct, personal, like writing to a colleague.
- **Format:** Curated digest or single-topic deep dive.
- **Tips:** Keep a consistent cadence (weekly/biweekly). Include a TL;DR at the top. Link to the full blog post for depth.

## Publish Checklist

When moving a topic to `published/`:

- [ ] Blog post live (canonical URL)
- [ ] LinkedIn post drafted and scheduled
- [ ] X/Twitter thread or tweet drafted and scheduled
- [ ] Mastodon post drafted and scheduled
- [ ] Facebook post drafted (if applicable)
- [ ] Newsletter inclusion planned (next issue)
- [ ] RSS feed updated (automatic if blog-based)
- [ ] Calendar updated with published date and links
- [ ] Topic file moved to `content/published/` with `published_date` set
