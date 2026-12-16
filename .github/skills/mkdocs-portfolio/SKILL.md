---
name: mkdocs-portfolio
description: "Use when editing the MkDocs portfolio/CV site: navigation in mkdocs.yml, Markdown sections (experience, projects, certifications, education, recommendations), theme overrides, custom CSS, images, Dockerfile build, or verifying the site with mkdocs build --strict."
---
# MkDocs Portfolio

## Layout

- `mkdocs.yml`: site config and `nav`. Every page in `nav` must exist under `docs/`; every new page
  must be added to `nav`.
- `docs/index.md` and `docs/sections/*.md`: content. `docs/assets/`: images and `custom.css`.
- `overrides/`: theme template overrides (`custom_dir`). Change templates only when CSS cannot do it.
- `Dockerfile` + `.github/workflows/`: the image build. Keep theme packages in the Dockerfile and in
  local verification identical.

## Workflow

1. Read the target section and its neighbours to match tone, heading levels, and card/list patterns.
2. Edit content. Facts (employers, dates, certifications, metrics, quotes) must come from the issue
   or existing content. Never invent them; mark gaps with `<!-- TODO: ... -->` and list them in the PR.
3. Assets: put images in `docs/assets/<topic>/`, prefer WebP under ~300 KB, always add alt text.
4. Verify:
   ```bash
   pip install mkdocs mkdocs-dracula-theme
   mkdocs build --strict
   ```
   `--strict` turns broken links and missing nav targets into failures. Fix all warnings you caused.
5. In the PR, describe visible changes per page so the owner can check them in the preview.

## Writing style

- English, first person, recruiter-friendly, short paragraphs and bullet points.
- Lead with impact: action + technology + measurable result when the source provides one.
- Keep certification names and dates exact; link to verification pages when available.
