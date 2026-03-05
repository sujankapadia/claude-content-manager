# Content Manager - Project Instructions

## Project Purpose

<!-- CUSTOMIZE THIS: Describe your content niche/topic -->
This is a content management system for tracking topics to write and speak about. Update this section with your specific focus area.

## Content Workflow

Topics move through a pipeline: `ideas/` -> `drafting/` -> `ready/` -> `published/`

When creating a new topic file, always use the frontmatter template in `content/ideas/_template.md`.

When moving a topic between stages, move the file to the appropriate directory and update `calendar.md` if it has a target date.

## File Conventions

- Topic filenames use kebab-case slugs: `my-topic-name.md`
- Asset folders match the topic slug: `assets/my-topic-name/`
- Keep frontmatter fields consistent with the template -- don't add ad-hoc fields without updating the template too

## Priorities

- **high** -- Timely or high-impact; work on these first
- **medium** -- Solid topics, no urgency
- **low** -- Someday/maybe; capture the idea and revisit later

## Platforms

Target platforms: LinkedIn, X/Twitter, Mastodon, Facebook, blog/RSS, email newsletter. See `distribution.md` for per-platform guidance.

## Common Workflows

These are the standard operations for managing content in this project. The user may phrase these differently -- interpret intent and match to the appropriate workflow.

### New topic

**Trigger:** User shares an idea, e.g., "new topic: [something]" or just describes something they want to write about.

**Steps:**
1. Read the template from `content/ideas/_template.md`
2. Create a new file in `content/ideas/{slug}.md` with frontmatter filled in from the user's input
3. Create `assets/{slug}/` directory if the user provides resources
4. Ask the user for any missing details (priority, formats, platforms) -- don't block on these, use sensible defaults
5. Update the quick stats in `README.md`

### What should I work on next?

**Trigger:** User asks what to prioritize, what's next, or for a backlog review.

**Steps:**
1. Read all topic files across `content/ideas/` and `content/drafting/`
2. Sort by priority (high > medium > low), then by target_date (soonest first)
3. Present a concise summary: title, status, priority, target date
4. Make a recommendation based on urgency and completeness

### Move topic to next stage

**Trigger:** User says "move X to drafting/ready/published" or similar.

**Steps:**
1. Find the topic file by slug or title
2. Move it to the target directory (`content/{stage}/`)
3. Update the `status` field in frontmatter
4. If moving to `published`, set `published_date`
5. Update `calendar.md` accordingly
6. If moving to `published`, remind the user of the publish checklist in `distribution.md`
7. Update the quick stats in `README.md`

### Adapt content for a platform

**Trigger:** User asks for a LinkedIn post, Twitter thread, etc. for a topic.

**Steps:**
1. Read the topic file
2. Read the platform's guidance in `distribution.md`
3. Generate content tailored to that platform's tone, format, and constraints
4. Present it for the user to review and edit

### Update the calendar

**Trigger:** User wants to schedule content or review the calendar.

**Steps:**
1. Read `calendar.md`
2. Apply the requested changes (add entries, move dates, etc.)
3. Cross-reference with topic files to keep dates in sync
