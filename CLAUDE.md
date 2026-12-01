# CLAUDE.md — leonewton.com

This repository is a one-page placeholder, not the Scott Clark site it was copied from.

## What ships

- `site/index.html` is the entire site: one lorem ipsum paragraph.
- No images, no articles, no blog, no CV, no fonts-as-assets, no build.
- GitHub Pages serves that file. `.github/workflows/pages.yml` uploads `site/` on every push to `main`.

## Do not

- Do not add images or article content unless Leo asks.
- Do not restore Astro, the content collections, Terraform, or the AWS deploy.
- Do not publish anything outside `site/`. The workflow artifact path stays `site` so README, changelog, and this file are not on the public site.
- Do not push to `main` unless Leo asks. A push deploys.
