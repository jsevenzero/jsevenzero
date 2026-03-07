# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

This is a **GitHub profile repository** for the user `jsevenzero`. It is a special GitHub repository where the `README.md` file is automatically rendered on the user's public GitHub profile page (github.com/jsevenzero).

This repository contains no source code, build systems, tests, or dependencies. It is purely a personal profile documentation repository.

## Repository Structure

```
jsevenzero/jsevenzero
└── README.md    # GitHub profile page content (rendered publicly)
```

## README.md Conventions

The `README.md` is the only meaningful file in this repository. It follows a simple bullet-point format using GitHub-flavored Markdown and emoji:

- `👋` - Introduction / greeting
- `👀` - Interests
- `🌱` - Current learning goals
- `💞️` - Collaboration interests
- `📫` - Contact information

The file also contains an HTML comment block (`<!--- ... --->`) explaining the special nature of this repository — leave that comment intact.

## Current Profile Content (as of 2026-03-07)

- **Username**: @jsevenzero
- **Interests**: small board computing, 3D printing, blockchain, agentic AI testing
- **Currently learning**: Python, Git, Marlin firmware development
- **Looking to collaborate on**: (not yet specified)
- **How to reach**: (not yet specified)

## Development Workflow

Since this repository has no code, build, or test infrastructure, the workflow is straightforward:

1. Edit `README.md` to update profile content
2. Commit with a descriptive message
3. Push to the appropriate branch

### Branch Strategy

- `main` / `master` — primary branch that renders on the GitHub profile
- `claude/...` — feature branches used by Claude for AI-assisted changes

### Making Changes

```bash
# Edit the profile
# Then commit and push
git add README.md
git commit -m "Update <section> in README"
git push -u origin <branch-name>
```

## Guidelines for AI Assistants

- **Only edit `README.md`** unless explicitly asked to add other files.
- **Preserve the HTML comment** at the bottom of README.md.
- **Keep the emoji convention** consistent with the existing format.
- **Do not add build systems, tests, or CI/CD** — this is intentionally a simple profile-only repository.
- **Do not create new files** unless the user explicitly requests them.
- When updating profile content, reflect the user's actual stated interests and goals — do not invent information.
