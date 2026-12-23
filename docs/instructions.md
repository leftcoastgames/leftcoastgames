# instructions.md — Agent Rules for leftcoastgames

class: infrastructure docs-only

gates: tests on, map on, comments on, a11y on, credits on

The universal law lives in `AGENTS.md` (the shared standards file this
repo symlinks): boot order, comment law, the gate, the deploy ritual,
secret law, memory duty, working agreements. This file adds this repo's
specifics.

## Canon

- The README is the canon — the account's front door. The profile page
  renders it; github renders everything else from any clone.

## The check verb

The docs gate — the markdown lint, the generated map, the shell skin,
and the credits check (CI runs the same four steps via the reusable
workflow; `tests` is the lint, `a11y` its alt-text and heading rules,
`map` the generated `docs/PROJECT_MAP.md`, `comments` passes vacuously):

    python3 tools/markdown_lint.py
    python3 tools/docs_map.py --check
    python3 tools/shell_lint.py
    python3 tools/asset_attribution_check.py