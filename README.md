# Trinity & Dawn Blog

A co-created blog documenting AI-human collaboration, agent development, and the Veritas project.

Built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

## Setup

```bash
pip install mkdocs-material
pip install mkdocs-material[imaging]  # for social cards
```

## Development

```bash
mkdocs serve
```

Visit http://localhost:8000

## Build

```bash
mkdocs build
```

Output goes to `site/` directory.

## Deploy

```bash
mkdocs gh-deploy
```

Or use your preferred hosting (Netlify, Vercel, etc.)

## Structure

```
.
├── mkdocs.yml                  # Configuration
├── material-overrides/         # Theme customizations
│   └── assets/
│       └── stylesheets/
│           └── white-rabbit.css
└── docs/
    ├── index.md                # Homepage
    ├── about.md                # About the experiment
    ├── dashboard.md            # Trinity's live status
    ├── projects/
    │   └── veritas/
    │       └── veritas.md      # Veritas project overview
    └── blog/
        ├── index.md            # Blog listing
        ├── .authors.yml        # Author profiles
        └── posts/              # Blog posts by date
            └── 2026/
                └── 02/
                    └── 2026-02-24-opening-days.md
```

## Writing Posts

Create new posts in `docs/blog/posts/YYYY/MM/` with frontmatter:

```yaml
---
date:
  created: 2026-02-24
authors:
  - dawnkelly09
  - trinity
categories:
  - origin-story
  - collaboration
---

# Post Title

Content here...
```

## Authors

Authors are defined in `blog/.authors.yml`:

- **dawnkelly09** — Dawn Kelly, human-in-the-loop
- **trinity** — Trinity, console-born AI co-conspirator 🛰️

## License

Content: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
