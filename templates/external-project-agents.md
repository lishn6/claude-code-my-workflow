# External Project AGENTS.md Template

Copy this file into the root of another paper or research project as
`AGENTS.md`. Then edit the workflow repository path below.

```md
# Project Instructions

This project uses an external Codex academic workflow repository as its
research, writing, review, and reproducibility guide.

## Workflow Repository

Use the workflow instructions from:

`/ABSOLUTE/PATH/TO/claude-code-my-workflow`

Before academic writing, paper review, data analysis, reproducibility checks,
lecture creation, or response-to-referees work, read from that workflow repo:

- `AGENTS.md`
- `CODEX.md`
- `CLAUDE.md`
- the relevant `.claude/skills/*/SKILL.md`
- the relevant `.claude/rules/` files
- the relevant `.claude/agents/` rubrics

Treat Claude Code slash commands in that repository as workflow documents, not
as automatically available Codex commands.

## Scope Boundary

- Apply the workflow repo's instructions to this project.
- Edit files only inside this project unless I explicitly approve editing the
  external workflow repository.
- Do not copy generated outputs back into the workflow repository.
- Do not assume paths from the workflow repository exist here; inspect this
  project's structure first.

## Working Pattern

For non-trivial tasks:

1. Read this `AGENTS.md`.
2. Read the external workflow repo's `AGENTS.md` and `CODEX.md`.
3. Read the task-relevant workflow file, for example:
   - `.claude/skills/review-paper/SKILL.md`
   - `.claude/skills/data-analysis/SKILL.md`
   - `.claude/skills/audit-reproducibility/SKILL.md`
   - `.claude/skills/verify-claims/SKILL.md`
   - `.claude/skills/respond-to-referees/SKILL.md`
4. Read only the rules and reviewer rubrics relevant to the task.
5. Before editing, summarize:
   - the goal
   - files you will inspect
   - files you expect to edit or create
   - verification checks you will run
6. Wait for my confirmation before editing if the task changes files or the
   requirements are ambiguous.
7. After editing, report changed files, checks run, and remaining risks.

## Example Requests

Review a paper:

```text
Use the external workflow repo's review-paper workflow to review `paper.tex`.
Read the relevant referee/editor rubrics first. Give me a plan before writing
the review.
```

Run a data analysis:

```text
Use the external workflow repo's data-analysis workflow to analyze
`data/mydata.csv`. First inspect the dataset and produce a Pre-Flight Report.
Wait for confirmation before writing scripts.
```

Audit reproducibility:

```text
Use the external workflow repo's audit-reproducibility workflow to compare
the numeric claims in `paper.tex` against the outputs from `scripts/`.
Flag unverifiable claims instead of guessing.
```

Verify claims:

```text
Use the external workflow repo's verify-claims workflow to check factual claims
in `draft.qmd` against the sources in `references/` and
`master_supporting_docs/`.
```

Respond to referees:

```text
Use the external workflow repo's respond-to-referees workflow to draft a response
letter from `referee_comments.md` and the revised manuscript.
```

## Verification Defaults

Use the narrowest relevant checks for this project. Examples:

- Documentation/prose: inspect the diff and check internal links.
- LaTeX: compile the target `.tex` file.
- Quarto: render the target `.qmd` from the project root.
- R: run the relevant script or `scripts/R/00_run_all.R` if present.
- Reproducibility: compare manuscript claims to generated tables, figures, and
  saved model outputs.

Do not invent command results. If a check cannot be run, say why.
```

