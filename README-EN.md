# technique-blogs

## Project Purpose

This repository is used to continuously capture experiences, reflections, and summaries from technical learning and practice. By writing and organizing content, it forms a searchable and reusable technical knowledge base. The source code is hosted on both [GitHub](https://github.com/myth8/technique-blogs) and [Gitee](https://gitee.com/crzzx/technique-blogs), making version management, backup, and public sharing easier.

## Directory Structure

```text
.
├── README.md      # Repository description
├── LICENSE        # MIT License
└── posts/         # Blog posts (organized by topic/date)
```

## Writing Conventions

- Each article should be an independent Markdown file under `posts/`, organized into subdirectories by topic.
- File names should use lowercase English words and hyphens, e.g. `posts/git/dual-push.md`.
- Use front matter at the beginning of each article to record the title, date, and tags:

```markdown
---
title: Push to GitHub and Gitee with a Single Command
date: 2026-12-15
tags: [git, workflow]
---
```

## Branch and Push

- The main branch is `master`.
- The local `origin` remote is configured with dual push URLs, so running `git push` once updates both GitHub and Gitee.

## License

[MIT](./LICENSE)