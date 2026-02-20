# CLAUDE.md

This file provides guidance for AI assistants (e.g., Claude Code) working in this repository.

## Repository Overview

This is the **GitHub Profile README** repository for [Tariq Massaoudi](https://www.tariqmassaoudi.com/). GitHub automatically displays the contents of `README.md` from a repository named after the user (`tariqmassaoudi/tariqmassaoudi`) on the user's public profile page at `https://github.com/tariqmassaoudi`.

It is a content-only repository — there is no application code, build system, test suite, or package manager.

## Repository Structure

```
tariqmassaoudi/
└── README.md     # GitHub profile page content (the sole source file)
```

## Key File

### `README.md`

The profile README mixes standard Markdown with inline HTML for layout control:

- **HTML centering** — `<h3 align="center">` and `<p align="center">` are used to center content, as GitHub's Markdown renderer does not support CSS classes.
- **External links** — Personal blog (`https://www.tariqmassaoudi.com/`) and LinkedIn profile.
- **Automated blog feed** — The section between the HTML comment markers below is managed by an external automation tool (e.g., a GitHub Action running on a schedule in another repository or via a third-party service):

  ```html
  <!--START_SECTION:posts-->
  ...automatically populated blog post links...
  <!--END_SECTION:posts-->
  ```

  **Do not manually edit content inside these markers.** Changes will be overwritten by the next automated run.

## Conventions

| Convention | Details |
|---|---|
| Markup | Markdown with inline HTML where Markdown is insufficient |
| HTML entities | Special characters may be encoded (e.g., `&#x2F;` for `/`) |
| Section markers | `<!--START_SECTION:name-->` / `<!--END_SECTION:name-->` delimit auto-managed blocks |
| No trailing newline concerns | A single trailing newline at end of file is acceptable |

## What to Edit vs. What to Leave Alone

**Safe to edit:**
- The heading, bio text, and link labels
- Adding new static sections (skills, stats badges, social links, etc.) outside the automated markers
- Styling via inline HTML attributes

**Do not edit:**
- Content between `<!--START_SECTION:posts-->` and `<!--END_SECTION:posts-->` — this is overwritten automatically

## Development Workflow

This repository has no build, lint, or test steps. The full workflow is:

1. Edit `README.md` directly.
2. Preview changes locally using any Markdown renderer that supports GitHub Flavored Markdown (GFM) and inline HTML, or push to a branch and open a pull request to preview via GitHub's diff view.
3. Commit and push to `master`.

```bash
git add README.md
git commit -m "Update profile README"
git push origin master
```

## Automated Blog Feed

The blog post list is updated by an external process using the section markers in `README.md`. The typical tooling for this pattern is the [`gautamkrishnar/blog-post-workflow`](https://github.com/gautamkrishnar/blog-post-workflow) GitHub Action, configured in a separate workflow file. That workflow:

- Fetches the RSS/Atom feed from the blog
- Replaces the content between the `START_SECTION:posts` and `END_SECTION:posts` markers
- Commits the update automatically

No workflow files are stored in this repository; the automation may live in a different workflow or a third-party service.

## Branches

| Branch | Purpose |
|---|---|
| `master` | Production branch — what appears on the public GitHub profile |
| `claude/*` | Temporary branches used by Claude Code for proposed changes |

## No CI/CD

There are no GitHub Actions workflows, no linters, and no automated checks configured in this repository. All validation is manual.
