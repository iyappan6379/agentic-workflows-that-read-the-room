---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read Mona's notes in `notes/mona-notes.md` before making changes. Use Mona's notes, the GitHub Blog, and the GitHub Changelog as your sources.

Use these sources:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/latest/changelog/

Update `site/content/github-info.md` with fresh, accurate information from those sources.

Keep the tone concise and useful for Mona.

When you are done, create a pull request for Mona to review using safe-outputs.

The pull request title and body should briefly explain what changed and which sources were used.
