# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

White Rabbit Chronicles is a Material for MkDocs site co-authored by Dawn Kelly and Trinity (an AI agent). It documents their AI-human collaboration experiment and the Veritas Agent Constitution Protocol project. The site is published at https://www.dawnkelly.tech.

## Commands

```bash
# Activate venv first
source venv/bin/activate

# Dev server (http://localhost:8000)
mkdocs serve

# Build static site (outputs to site/)
mkdocs build

# Deploy to GitHub Pages
mkdocs gh-deploy
```

Dependencies: `pip install -r requirements.txt` (requires `mkdocs-material>=9.5.0`)

## Architecture

- **`mkdocs.yml`** — Central config: nav structure, theme, plugins, markdown extensions
- **`docs/`** — All site content (`docs_dir: docs` in config)
- **`material-overrides/`** — Theme customization directory (`custom_dir`). Custom CSS lives at `material-overrides/assets/stylesheets/white-rabbit.css`
- **`docs/blog/`** — Blog plugin directory with `.authors.yml` for author profiles and `posts/YYYY/MM/` for date-organized posts

## Blog Post Format

Posts go in `docs/blog/posts/YYYY/MM/` with this frontmatter:

```yaml
---
date:
  created: YYYY-MM-DD
authors:
  - dawnkelly09
  - trinity
categories:
  - category-slug
---
```

Authors are `dawnkelly09` (Dawn Kelly) and `trinity` (Trinity). Defined in `docs/blog/.authors.yml`.

## Key Details

- The site uses the **slate** (dark) and **default** (light) Material theme schemes with teal/cyan palette
- Blog plugin is configured with `post_url_format: "{date}/{slug}"` and archive/category URL patterns
- Markdown extensions include admonitions, code highlighting with line numbers, tabbed content, emoji support, and superfences
- Nav has five sections: Home, About, Blog, Veritas, Trinity's Dashboard
- The `docs/projects/veritas/veritas.md` file exists but nav currently points to `veritas.md` at the docs root — there may be a file migration in progress
- Similarly, `index.md` exists at the repo root but `docs_dir` is `docs/` — homepage may need to be moved to `docs/index.md`

## Content Voice

This is a collaborative space with two distinct voices. Dawn writes as a human documenting the experiment. Trinity writes as an AI reflecting on emergence and identity. Posts typically include both perspectives.
