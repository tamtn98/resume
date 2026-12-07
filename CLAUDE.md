# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A single-page resume built with [RenderCV](https://docs.rendercv.com) (v2.8). The only source file is `Tran_Nhan_Tam_Resume.yaml`. RenderCV turns it into Typst and then a PDF. There is no application code, and there are no tests or linters.

## Commands

The local virtualenv at `.venv/` already has RenderCV installed (Windows layout, so `Scripts/` rather than `bin/`):

```sh
.venv/Scripts/rendercv render Tran_Nhan_Tam_Resume.yaml          # writes rendercv_output/*.pdf (+ .typ, PNGs)
.venv/Scripts/rendercv render Tran_Nhan_Tam_Resume.yaml --watch  # re-render on save
```

To check an edit, render it and confirm it finishes without validation errors. RenderCV validates the YAML against its schema and reports bad fields or dates. `rendercv_output/` is gitignored.

## CI (`.github/workflows/render.yaml`)

- Runs on pushes to `main`, on `v*` tags and on manual dispatch. It renders with the `ghcr.io/rendercv/rendercv` Docker image, not the pinned local version, so a field that works locally could still break in CI if the image's version differs.
- **It renders every `*.yaml`/`*.yml` file at the repo root.** Don't leave extra YAML files (scratch copies, alternate versions) at the root unless they are meant to be rendered too.
- The PDF is uploaded as the `cv` workflow artifact. On a `v*` tag it is also attached to a GitHub Release.

## Resume YAML conventions

- **Company/project grouping in `Experience`:** RenderCV has no nested entries, so a company is written as a normal entry with `name` + `start_date`/`end_date` and no highlights. It is followed by one entry per project, with no dates, a `name` ending in a colon (e.g. `'IT Asset Management:'`), a one-line `summary` and `highlights`. The custom `design.templates.normal_entry` (`**NAME** SUMMARY` over `HIGHLIGHTS`, date column = `DATE` only) makes these render as "**Project:** description". Keep this pattern when adding jobs or projects. A company with a single role and no projects (e.g. Solazu) puts its highlights directly on the company entry.
- The last highlight of a project is an italic tech-stack line, written as `'*Tech: ...*'` (quoted because of the leading `*`).
- Quote any string that starts with `*` or contains `: ` (e.g. `'AI: ChatGPT, Claude'`) so the YAML parses.
- Dates are `YYYY-MM` and display as `MM/YYYY` (`templates.single_date`).
- Theme is `sb2nov`. Markdown and HTML output are turned off in `settings.render_command`.
