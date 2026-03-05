# claude-content-manager

A markdown-based content management system powered by [Claude Code](https://claude.ai/claude-code). Track topics, manage a content pipeline, and distribute across platforms -- all from your terminal.

## Getting Started

1. Clone or copy this template into a new project
2. Edit `CLAUDE.md` -- update the **Project Purpose** section with your topic/niche
3. Edit `distribution.md` -- customize hashtags and platform-specific guidance for your audience
4. Start creating topics: just tell Claude Code about an idea and it handles the rest

## How It Works

Claude Code reads the `CLAUDE.md` file in this project and understands how to manage your content. You interact with it naturally:

- **"New topic: [your idea]"** -- Creates a topic file with structured frontmatter
- **"What should I work on next?"** -- Reviews your backlog by priority and target dates
- **"Move [topic] to drafting/ready/published"** -- Moves content through the pipeline
- **"Write a LinkedIn version of [topic]"** -- Adapts content per platform guidelines
- **"Show me the calendar"** -- Reviews and updates your content schedule

## Content Pipeline

| Status | Location | Description |
|--------|----------|-------------|
| Idea | `content/ideas/` | Raw topics and concepts to explore |
| Drafting | `content/drafting/` | Actively being written or outlined |
| Ready | `content/ready/` | Complete and ready to publish |
| Published | `content/published/` | Live content (archived here) |

## Quick Stats

<!-- Update these as content moves through the pipeline -->

- **Ideas:** 0
- **Drafting:** 0
- **Ready:** 0
- **Published:** 0

## Structure

```
CLAUDE.md           # Project instructions for Claude Code (customize this)
content/            # Topic files organized by status
assets/             # Per-topic resources (screenshots, code samples, links)
calendar.md         # Content calendar
distribution.md     # Platform templates and publish checklists
scripts/            # Automation (RSS generation, etc.)
```

## Topic File Format

Each topic is a markdown file with YAML frontmatter. See `content/ideas/_template.md` for the format, or just describe an idea to Claude Code and it will create one for you.

## Requirements

- [Claude Code](https://claude.ai/claude-code) CLI
