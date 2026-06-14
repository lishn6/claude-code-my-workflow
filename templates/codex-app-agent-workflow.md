# Codex App Workflow For External Projects

This is the recommended workflow if you usually use the Codex desktop app by
opening a project folder.

## Goal

Use this repository as a reusable academic workflow library while keeping your
paper, data, and project files in a separate project folder.

Your paper project keeps only a lightweight `AGENTS.md`. The workflow logic
stays in your local `claude-code-my-workflow` repository on the
`codex-adaptation` branch.

## One-Time Setup

### 1. Prepare the workflow repository

Make sure you have this repository locally and that it is on the
`codex-adaptation` branch.

If you already prepared it, you do not need to do anything else here. You only
need its absolute local path, for example:

```text
/Users/dashu_li/Documents/Codex/claude-code-my-workflow
```

### 2. Add an AGENTS.md file to your paper project

Open your paper project folder in Finder or your editor. In the project root,
create:

```text
AGENTS.md
```

Use the template from the workflow repository:

```text
templates/external-project-agents.md
```

Copy that template into your paper project's `AGENTS.md`, then replace:

```text
/ABSOLUTE/PATH/TO/claude-code-my-workflow
```

with the actual absolute path to your local workflow repository.

## Daily Use In Codex App

1. Open the Codex app.
2. Open your paper project folder, not the workflow repository.
3. Start a task in chat.
4. Ask Codex to use the external workflow repository's relevant skill.
5. Codex should read this project's `AGENTS.md`, then the workflow repo's
   `AGENTS.md`, `CODEX.md`, and relevant `.claude/skills/*/SKILL.md`.
6. Codex should give you a plan before editing.
7. Confirm the plan.
8. Let Codex execute, verify, and report.

## Default Starter Prompt

Use this when starting work in a paper project:

```text
Please use this project's AGENTS.md and the external academic workflow repo it
references.

For this task, first read:
- this project's AGENTS.md
- the workflow repo's AGENTS.md
- the workflow repo's CODEX.md
- the relevant .claude/skills/*/SKILL.md
- any relevant .claude/rules/ and .claude/agents/ rubrics

Before editing, tell me your plan, files you will inspect, files you expect to
edit or create, and verification checks you will run. Wait for my confirmation.
```

## Common Task Prompts

### Review a paper

```text
Use the external workflow repo's review-paper workflow to review `paper.tex`.
Read the relevant referee/editor rubrics first. Focus on argument,
identification, econometrics, literature positioning, and writing. Give me a
plan before writing the review.
```

### Run a data analysis

```text
Use the external workflow repo's data-analysis workflow to analyze
`data/mydata.csv`. First inspect the dataset and produce a Pre-Flight Report:
variables, row count, missingness, task interpretation, and planned scripts.
Wait for confirmation before writing code.
```

### Audit reproducibility

```text
Use the external workflow repo's audit-reproducibility workflow to compare the
numeric claims in `paper.tex` against scripts, tables, figures, and saved model
outputs in this project. Mark unverifiable claims honestly instead of guessing.
```

### Verify claims

```text
Use the external workflow repo's verify-claims workflow to check factual claims
in `draft.qmd` against this project's provided sources. Do not use unsupported
claims or invented citations.
```

### Respond to referees

```text
Use the external workflow repo's respond-to-referees workflow to draft a
response letter from `referee_comments.md` and the revised manuscript. First
produce a concern map and wait for confirmation.
```

### Create lecture materials

```text
Use the external workflow repo's create-lecture workflow to create lecture
materials on [TOPIC]. First read the knowledge base and relevant slide rules,
then propose an outline and wait for confirmation before drafting.
```

## Recommended Rhythm

Use this loop for serious work:

1. You state the task.
2. Codex reads the project `AGENTS.md`.
3. Codex reads the external workflow instructions.
4. Codex proposes a plan.
5. You confirm or revise the plan.
6. Codex edits or writes.
7. Codex runs relevant checks.
8. Codex reports changed files, results, and remaining risks.

## Maintenance Pattern

- Keep the workflow repository's `main` branch available for syncing upstream.
- Keep your Codex-specific adjustments on `codex-adaptation`.
- In paper projects, use a lightweight `AGENTS.md` that points to the workflow
  repository. Do not copy the full `.claude/` directory into every paper project
  unless you intentionally want a forked workflow for that project.

