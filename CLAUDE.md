# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Antoan Yosifov's portfolio, live at https://antoanyosifov.com. It is a static Hugo site with a customised copy of the `hugo-noir` theme.

## Way of working

Agreed with Antoan on 30 Dec 2026.

- Antoan's Master Plan project decides hours, priorities, build order and way of working. This repository decides its own technical facts.
- Small fixes and content updates continue here. The full technology rework is on hold until Antoan says it starts.
- There are no fixed hours and no deadline.
- Claude leads, picks the tools and builds a working first version. Antoan learns along the way, so don't turn tasks into step-by-step lessons.
- Name a real risk once, with the safe way to do it, then continue.
- Make small technical fixes in a pull request without asking first.
- Ask Antoan about product decisions, and before spending money, deleting data or a first public deploy. The look of the site is a product decision, so Antoan approves it.
- Antoan publishes the site. Never run the deploy scripts or push to `gh-pages` for them.
- Ask before restoring any content or files that were removed from the site. The project instructions name the specific ones.

## Commands

```bash
hugo server            # local preview with live reload
hugo -d /tmp/site      # production build outside the repository
```

- Hugo 0.160.1 is known to build the site. No version is pinned.
- There is no linter, test suite, CI or npm step. Check a change by building it and looking at the affected pages, including at phone width.
- The build prints two "duplicate menu entry" warnings, for Education and Projects. They are known: both entries are defined in `config.toml` and in the page's front matter.

## Architecture

- **Content is mostly in `config.toml`, not `content/`.** Projects, education, certificates, course modules and contact details are `[params]` entries that the layouts loop over. Only About and Contact render text from their Markdown file. The text in `content/_index.md` is not shown.
- **House of Chaos is the exception.** It is written directly into `layouts/index.html` and `layouts/_default/projects.html`, so change both. The home page's tech stack and education summary are also written into `layouts/index.html`.
- **The home page shows the first two `params.projects` entries**, so their order in `config.toml` matters.
- **An education entry without `certificateLink` renders as the diploma.** Entries with one go to the certificates grid.
- **Root `layouts/` overrides the theme.** Edit there first. The header, footer and Google Analytics tag have no override and live in `themes/hugo-noir/layouts/partials/`. The theme is committed here as ordinary files, not a submodule.
- **Styling has no build step.** Tailwind and Devicon load from CDNs in `layouts/_default/baseof.html`, and each layout carries its own `<style>` and `<script>` blocks. The theme's `tailwind.config.js` and `assets/css/main.css` are not used by the site.

## Deployment

GitHub Pages serves the `gh-pages` branch, with DNS on Cloudflare. Merging to `main` does not publish anything. Antoan runs `deploy.sh` (or `deploy.ps1` on Windows), which builds the site, replaces the contents of `gh-pages` and force-pushes it.

Two traps in the scripts:

- They delete `CNAME` from `gh-pages`, which drops the custom domain until it is added back by hand.
- They delete everything in the working folder except `.git` and the script itself, including untracked and ignored files. Commit or move anything worth keeping first.
