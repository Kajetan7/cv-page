# cv-page

Personal portfolio/CV site for `mroske.pro`, built with MkDocs and the `dracula` theme. This
repository is **public** and represents the owner professionally: accuracy matters more than volume.

## Layout

- `mkdocs.yml`: site config and navigation.
- `docs/index.md`, `docs/sections/*.md`: content (experience, projects, certifications, education,
  recommendations). `docs/assets/`: images and `custom.css`.
- `overrides/`: theme template overrides (header, footer, sidebar, search box).
- `Dockerfile`: `python:3.11-slim` with `mkdocs` and `mkdocs-dracula-theme`, serving on port 8000.
- `.github/workflows/build-and-push.yml`: on push to `main`, builds and pushes
  `kajetan7/homelab:latest` to Docker Hub. Azure App Service (defined in `Kajetan7/homelab-infra`,
  `cv-page/`) runs that image, so a merge to `main` is a production deployment.

## Rules

- Never invent facts about the owner (employers, dates, certifications, metrics, quotes). Missing
  facts become `<!-- TODO -->` markers listed in the PR.
- Verify with `mkdocs build --strict`; keep `nav` and files in sync.
- Images: optimised (WebP preferred), with alt text, stored under `docs/assets/<topic>/`.
- Keep the Dockerfile and the verification environment on the same MkDocs/theme packages.
- Known debt (do not copy): workflow uses `actions/checkout@v3` and the `latest` image tag only.
