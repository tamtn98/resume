# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Resumes built with [RenderCV](https://docs.rendercv.com) (v2.8). Each `*.yaml`/`*.yml` file at the repo root is one resume (currently just `Tran_Nhan_Tam_Resume.yaml`). RenderCV turns it into Typst and then a PDF. CI publishes the PDFs, named `<yaml-basename>.pdf`, to a rolling GitHub Release tagged `latest`. PDFs are not committed to the repo. There is no application code, and there are no tests or linters.

## Commands

The local virtualenv at `.venv/` already has RenderCV installed (Windows layout, so `Scripts/` rather than `bin/`):

```sh
.venv/Scripts/rendercv render Tran_Nhan_Tam_Resume.yaml -nopng                 # Typst to rendercv_output/, PDF named after cv.name
.venv/Scripts/rendercv render Tran_Nhan_Tam_Resume.yaml -nopng --watch         # re-render on save
.venv/Scripts/rendercv render X.yaml -nopng --pdf-path rendercv_output/pdf/X.pdf  # same naming CI uses
```

On Windows, set `PYTHONIOENCODING=utf-8` (or `$env:PYTHONIOENCODING='utf-8'`). Otherwise RenderCV crashes with a `UnicodeEncodeError` when it prints its ✓ summary, which makes a successful render look like a failure.

To check an edit, render it and confirm it finishes without validation errors. RenderCV validates the YAML against its schema and reports bad fields or dates. `rendercv_output/` is gitignored scratch. Don't commit PDFs.

## CI (`.github/workflows/render.yaml`)

- **Triggers:** pushes to `main` that touch a root `*.yaml`/`*.yml` file or the workflow file itself, plus manual dispatch. Editing README or CLAUDE.md does not start it. A newer push cancels an older run that is still going.
- **What it does:** renders every root YAML (`X.yaml` → `X.pdf`), deletes the `latest` release and its tag, then recreates it at the pushed commit with all the PDFs attached and marks it Latest. There is always exactly one release, and a deleted YAML's PDF disappears from it. **Any YAML at the root is treated as a resume**, so don't leave scratch YAML files there.
- It also force-pushes the same PDFs, plus a small README, as a single orphan commit to the `pdf` branch. This exists because GitHub previews PDFs stored in a branch, while release assets can only be downloaded. Never work on or merge the `pdf` branch, since it is overwritten on every run.
- The workflow never commits to `main`, so there's no need to pull after pushing. Stable download URL: `https://github.com/<owner>/<repo>/releases/download/latest/<yaml-basename>.pdf`. The repo is private, so release links need repo access.
- CI renders with the `ghcr.io/rendercv/rendercv` Docker image, not the pinned local version, so a field that works locally could still break in CI if the image's version differs.

## Resume YAML conventions

- **Company/project grouping in `Experience`:** RenderCV has no nested entries, so a company is written as a normal entry with `name` + `start_date`/`end_date` and no highlights. It is followed by one entry per project, with no dates, a `name` ending in a colon (e.g. `'IT Asset Management:'`), a one-line `summary` and `highlights`. The custom `design.templates.normal_entry` (`**NAME** SUMMARY` over `HIGHLIGHTS`, date column = `DATE` only) makes these render as "**Project:** description". Keep this pattern when adding jobs or projects.
- The last highlight of a project is an italic tech-stack line, written as `'*Tech: ...*'` (quoted because of the leading `*`).
- Quote any string that starts with `*` or contains `: ` (e.g. `'AI: ChatGPT, Claude'`) so the YAML parses.
- Dates are `YYYY-MM` and display as `MM/YYYY` (`templates.single_date`).
- Theme is `sb2nov`. Markdown and HTML output are turned off in `settings.render_command`.
