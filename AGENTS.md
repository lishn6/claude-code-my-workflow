# Codex Instructions

This repository was originally designed for Claude Code. When working in Codex,
use the Claude-specific assets as workflow references, not as automatically
loaded runtime configuration.

## Operating Principles

- Start non-trivial tasks with a brief plan: goal, steps, files to inspect,
  files to edit or create, and verification commands.
- If requirements are unclear or the choice changes the research/design
  direction, ask before editing.
- Prefer minimal, local changes that preserve the upstream Claude Code workflow.
- Do not invent file paths, command results, data contents, citations, or model
  capabilities. Inspect first, then summarize.
- Preserve user changes. Do not revert unrelated edits or run destructive git
  commands unless explicitly requested.
- Verify after editing with the narrowest relevant checks available.

## How To Use The Existing Workflow Assets

- `CLAUDE.md` is the original Claude Code project memory. Read it for project
  structure, academic conventions, quality thresholds, and common commands.
- `.claude/rules/` contains reusable policy and review rubrics. Load only the
  rules relevant to the files being changed.
- `.claude/skills/*/SKILL.md` contains task workflows. In Codex, these are not
  slash commands. When the user asks for a known workflow, read the matching
  `SKILL.md` and follow its phases manually.
- `.claude/agents/` contains reviewer personas. Use them as checklists/rubrics
  for reviews; do not assume Codex can invoke them as Claude Code agents.
- `.claude/settings.json` and `.claude/hooks/` are Claude Code runtime
  configuration. Do not treat their permissions or hooks as active in Codex.

## Common Workflow Mapping

Use these natural-language mappings when the user asks for Claude-style
commands in Codex:

- `/create-lecture`: read `.claude/skills/create-lecture/SKILL.md`, then create
  or revise Beamer lecture materials in batches with user approval.
- `/data-analysis`: read `.claude/skills/data-analysis/SKILL.md`, inspect the
  dataset first, then build a numbered analysis pipeline under `scripts/R/`.
- `/review-paper`: read `.claude/skills/review-paper/SKILL.md` and the relevant
  referee/editor agent rubrics before producing a manuscript review.
- `/audit-reproducibility`: read the skill and compare manuscript claims to
  script outputs and saved tables/figures.
- `/verify-claims`: perform a source-grounded claim check; mark unverifiable
  claims honestly instead of filling gaps.
- `/commit`: run the quality/surface checks described in the skill, stage
  specific files only, and commit only when the user explicitly asks.

## File And Output Conventions

- Use the repository's existing academic structure for persistent project
  artifacts: `Slides/`, `Quarto/`, `scripts/`, `quality_reports/`, `templates/`.
- Use `work/` only for temporary Codex scratch files if the current environment
  provides it outside the repo.
- Put user-facing exported deliverables in `outputs/` only when working in a
  projectless Codex workspace that provides that folder.
- Keep `quality_reports/` for plans, reviews, audits, checkpoints, and decision
  records that belong to the project.

## Verification Checklist

Before reporting completion, consider the relevant checks:

- Documentation-only edits: inspect the diff and check links/paths.
- LaTeX slides: compile with the documented XeLaTeX sequence or the
  `/compile-latex` workflow translated to shell commands.
- Quarto slides/sites: render with Quarto from the repository root.
- R analysis: run the numbered script or pipeline entrypoint, then review
  generated tables/figures and session information.
- Workflow metadata changes: run `./scripts/check-surface-sync.sh` when counts
  of skills, agents, rules, or hooks may have changed.
- Palette/theme changes: run `./scripts/check-palette-sync.sh`.
- Broad academic artifact changes: run or manually apply the relevant reviewer
  rubric from `.claude/agents/`.

