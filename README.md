# GitHub Skills

A consolidated repository containing my completed [GitHub Skills](https://learn.github.com/skills) hands-on exercises, imported into dedicated subdirectories while preserving the **complete original Git commit histories** (including original commit SHAs, authors, author dates, committer dates, and messages) via `git subtree` (without `--squash`).

## Purpose

Instead of scattering completed learning exercises across separate small repositories, this repository brings them together under one roof for easier browsing, reference, and portfolio organization — without losing any original Git history or deleting the source repositories.

## Table of Contents

- [Included Skills](#included-skills)
- [Skill Details](#skill-details)
  - [Introduction to GitHub](#introduction-to-github)
  - [Communicate using Markdown](#communicate-using-markdown)
  - [GitHub Pages](#github-pages)
  - [Code with Codespaces](#code-with-codespaces)
  - [Scale Institutional Knowledge using Copilot Spaces](#scale-institutional-knowledge-using-copilot-spaces)
  - [Integrate MCP with Copilot](#integrate-mcp-with-copilot)
- [Git History Preservation](#git-history-preservation)
- [Archived Issues & Pull Requests](#archived-issues--pull-requests)
- [License](#license)

## Included Skills

| Skill | Folder | Original Repository | Default Branch | Commits Preserved | Date Range |
| --- | --- | --- | --- | ---: | --- |
| Introduction to GitHub | [`introduction-to-github/`](./introduction-to-github) | [premwizard/skills-introduction-to-github](https://github.com/premwizard/skills-introduction-to-github) | `main` | 11 | 2026-06-07 |
| Communicate using Markdown | [`communicate-using-markdown/`](./communicate-using-markdown) | [premwizard/skills-communicate-using-markdown](https://github.com/premwizard/skills-communicate-using-markdown) | `main` | 8 | 2026-06-08 |
| GitHub Pages | [`github-pages/`](./github-pages) | [premwizard/skills-github-pages](https://github.com/premwizard/skills-github-pages) | `main` | 7 | 2026-06-08 |
| Code with Codespaces | [`code-with-codespaces/`](./code-with-codespaces) | [premwizard/skills-code-with-codespaces](https://github.com/premwizard/skills-code-with-codespaces) | `main` | 7 | 2026-06-09 – 2026-06-22 |
| Scale Institutional Knowledge using Copilot Spaces | [`scale-institutional-knowledge-using-copilot-spaces/`](./scale-institutional-knowledge-using-copilot-spaces) | [premwizard/skills-scale-institutional-knowledge-using-copilot-spaces](https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces) | `main` | 8 | 2026-06-23 – 2026-07-05 |
| Integrate MCP with Copilot | [`integrate-mcp-with-copilot/`](./integrate-mcp-with-copilot) | [premwizard/skills-integrate-mcp-with-copilot](https://github.com/premwizard/skills-integrate-mcp-with-copilot) | `main` | 6 | 2026-07-05 – 2026-10-10 |

**Total preserved original commits:** 47 (excluding the repository initialization commit, subtree merge commits, and README update).

## Skill Details

### Introduction to GitHub

- **Folder:** [`introduction-to-github/`](./introduction-to-github)
- **Original repository:** https://github.com/premwizard/skills-introduction-to-github
- **Description:** Foundational GitHub workflow exercise covering branches, commits, pull requests, reverts, and merging. The `PROFILE.md` file was added, edited, reverted, re-added, and later deleted as part of the branch/PR commit history.

### Communicate using Markdown

- **Folder:** [`communicate-using-markdown/`](./communicate-using-markdown)
- **Original repository:** https://github.com/premwizard/skills-communicate-using-markdown
- **Description:** Practice communicating effectively on GitHub with Markdown formatting. Includes `day-1.md` with structured daily learning notes, task lists, and command snippets created via the `start-blog` pull request.

### GitHub Pages

- **Folder:** [`github-pages/`](./github-pages)
- **Original repository:** https://github.com/premwizard/skills-github-pages
- **Description:** Static site and blog setup using GitHub Pages and Jekyll. Includes `_config.yml`, an introduction homepage in `index.md`, and an initial blog post at `_posts/2026-06-08-First-Post.md`.

### Code with Codespaces

- **Folder:** [`code-with-codespaces/`](./code-with-codespaces)
- **Original repository:** https://github.com/premwizard/skills-code-with-codespaces
- **Description:** Configuring and developing inside GitHub Codespaces. Includes `.devcontainer/devcontainer.json` with custom features and extensions, `.devcontainer/postCreate.sh`, `.vscode/launch.json`, and `src/hello.py`.

### Scale Institutional Knowledge using Copilot Spaces

- **Folder:** [`scale-institutional-knowledge-using-copilot-spaces/`](./scale-institutional-knowledge-using-copilot-spaces)
- **Original repository:** https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces
- **Description:** Organizing and scaling team documentation with GitHub Copilot Spaces. Includes OctoAcme project management documentation under `docs/`, expanded role/persona definitions, a persona mapping checklist, and a comprehensive `docs/README.md`.

### Integrate MCP with Copilot

- **Folder:** [`integrate-mcp-with-copilot/`](./integrate-mcp-with-copilot)
- **Original repository:** https://github.com/premwizard/skills-integrate-mcp-with-copilot
- **Description:** Integrating Model Context Protocol (MCP) servers with GitHub Copilot in VS Code. Includes `.vscode/mcp.json` configuration, a Python web application (`src/app.py`) with static frontend and admin UI assets (`src/static/`), persistent SQLite database support, and `requirements.txt`.

## Git History Preservation

Each source repository was imported sequentially with:

```bash
git subtree add --prefix=<folder> https://github.com/premwizard/<repository>.git main
```

Because `--squash` was **not** used:

- Every original commit from each source repository is preserved as-is with its original commit SHA, author, email, author date, committer date, and message.
- You can inspect the original commit history (with original dates) of any specific skill via its subtree merge commit's second parent:
  ```bash
  git log <subtree-split-commit>
  ```
  or list all subtree merge commits and their `git-subtree-split` source commits:
  ```bash
  git log --merges --grep="git-subtree-dir:"
  ```
  > **Note:** With `git subtree add`, original commits keep their exact original SHAs and paths, so `git log -- <folder>` and folder-level views show the import merge commit date, while `git log`, `git log --graph`, and `git log <subtree-split-commit>` show every original commit with its exact original date.
- Each import also added a subtree merge commit pointing to the original repository's `main` commit as its second parent (`git log --merges --grep="git-subtree-dir:"`).
- All original repositories remain untouched on GitHub.

## Archived Issues & Pull Requests

All **20 issues** (open and closed, with **92 comments**) and **7 pull requests** (open, closed, and merged, with changed files, reviews, and metadata) from the original repositories are archived in Markdown and raw JSON inside each skill folder, preserving exact original `#numbers`, authors, and timestamps:

| Skill Folder | Archive Index | Issues | PRs |
| --- | --- | ---: | ---: |
| [`introduction-to-github/`](./introduction-to-github) | [github-archive/](./introduction-to-github/github-archive/README.md) | 1 | 3 |
| [`communicate-using-markdown/`](./communicate-using-markdown) | [github-archive/](./communicate-using-markdown/github-archive/README.md) | 1 | 1 |
| [`github-pages/`](./github-pages) | [github-archive/](./github-pages/github-archive/README.md) | 1 | 0 |
| [`code-with-codespaces/`](./code-with-codespaces) | [github-archive/](./code-with-codespaces/github-archive/README.md) | 1 | 0 |
| [`scale-institutional-knowledge-using-copilot-spaces/`](./scale-institutional-knowledge-using-copilot-spaces) | [github-archive/](./scale-institutional-knowledge-using-copilot-spaces/github-archive/README.md) | 3 | 2 |
| [`integrate-mcp-with-copilot/`](./integrate-mcp-with-copilot) | [github-archive/](./integrate-mcp-with-copilot/github-archive/README.md) | 13 | 1 |

## License

Each imported skill directory retains its original `LICENSE` file from its source GitHub Skills repository.
