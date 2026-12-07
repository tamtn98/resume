# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Resumes built with [RenderCV](https://docs.rendercv.com) (v2.8). Each `*.yaml`/`*.yml` file at the repo root is one resume (currently just `Tran_Nhan_Tam_Resume.yaml`). RenderCV turns it into Typst and then a PDF, which is committed as `pdf/<yaml-basename>.pdf`. There is no application code, and there are no tests or linters.

## Commands

The local virtualenv at `.venv/` already has RenderCV installed (Windows layout, so `Scripts/` rather than `bin/`):

```sh
.venv/Scripts/rendercv render Tran_Nhan_Tam_Resume.yaml -nopng                 # Typst to rendercv_output/, PDF named after cv.name
.venv/Scripts/rendercv render Tran_Nhan_Tam_Resume.yaml -nopng --watch         # re-render on save
.venv/Scripts/rendercv render X.yaml -nopng --pdf-path pdf/X.pdf               # same output path CI uses
```

On Windows, set `PYTHONIOENCODING=utf-8` (or `$env:PYTHONIOENCODING='utf-8'`). Otherwise RenderCV crashes with a `UnicodeEncodeError` when it prints its ✓ summary, which makes a successful render look like a failure.

To check an edit, render it and confirm it finishes without validation errors. RenderCV validates the YAML against its schema and reports bad fields or dates. `rendercv_output/` is gitignored scratch. `pdf/` is CI-owned, so don't commit locally rendered PDFs there.

## CI (`.github/workflows/render.yaml`)

- **Triggers:** pushes to `main` that touch a root `*.yaml`/`*.yml` file or the workflow file itself, `v*` tags (path filters don't apply to tags) and manual dispatch. Editing README, CLAUDE.md or `pdf/` does not start it.
- **What it renders:** on a normal push, only the root YAMLs added or modified in that push. On manual dispatch, tags, or a change to the workflow file, it renders every root YAML. **Any YAML at the root is treated as a resume**, so don't leave scratch YAML files there.
- **Output:** `X.yaml` → `pdf/X.pdf` via `--pdf-path`. A PDF whose YAML no longer exists is deleted. The bot commits changes in `pdf/` back to `main` ("Render PDFs (...)"). Bot commits made with `GITHUB_TOKEN` don't re-trigger workflows, so there's no loop. Pull before pushing again after a resume change, because CI will have added a commit.
- The README's PDF list, between `<!-- pdf-list:start -->` and `<!-- pdf-list:end -->`, is regenerated from `pdf/*.pdf` on every run and committed with the PDFs. Don't edit between the markers by hand. Text outside them is kept.
- On a `v*` tag, the PDFs are attached to a GitHub Release instead of being committed.
- CI renders with the `ghcr.io/rendercv/rendercv` Docker image, not the pinned local version, so a field that works locally could still break in CI if the image's version differs.

## Resume YAML conventions

- **Company/project grouping in `Experience`:** RenderCV has no nested entries, so a company is written as a normal entry with `name` + `start_date`/`end_date` and no highlights. It is followed by one entry per project, with no dates, a `name` ending in a colon (e.g. `'IT Asset Management:'`), a one-line `summary` and `highlights`. The custom `design.templates.normal_entry` (`**NAME** SUMMARY` over `HIGHLIGHTS`, date column = `DATE` only) makes these render as "**Project:** description". Keep this pattern when adding jobs or projects. A company with a single role and no projects (e.g. Solazu) puts its highlights directly on the company entry.
- The last highlight of a project is an italic tech-stack line, written as `'*Tech: ...*'` (quoted because of the leading `*`).
- Quote any string that starts with `*` or contains `: ` (e.g. `'AI: ChatGPT, Claude'`) so the YAML parses.
- Dates are `YYYY-MM` and display as `MM/YYYY` (`templates.single_date`).
- Theme is `sb2nov`. Markdown and HTML output are turned off in `settings.render_command`.
