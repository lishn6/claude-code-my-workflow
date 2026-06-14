# Terminal Workflow For External Projects

Use this version if you usually work from a terminal and launch Codex from a
project directory. If you normally use the Codex desktop app, prefer
`templates/codex-app-agent-workflow.md`.

## Goal

Use this repository as a reusable academic workflow library from another paper
or research project.

## One-Time Setup

### 1. Clone the workflow repository

```bash
git clone https://github.com/lishn6/claude-code-my-workflow.git
cd claude-code-my-workflow
git switch codex-adaptation
```

If the repository is already cloned:

```bash
cd /path/to/claude-code-my-workflow
git fetch
git switch codex-adaptation
```

Record its absolute path:

```bash
pwd
```

### 2. Add AGENTS.md to your paper project

Go to your paper project:

```bash
cd /path/to/my-paper-project
```

Create an `AGENTS.md` file by copying the template:

```bash
cp /path/to/claude-code-my-workflow/templates/external-project-agents.md AGENTS.md
```

Open `AGENTS.md` and replace:

```text
/ABSOLUTE/PATH/TO/claude-code-my-workflow
```

with the actual absolute path from `pwd`.

## Daily Use From Terminal

1. `cd` into your paper project.
2. Start Codex from that project directory.
3. Ask Codex to use the external workflow repo's relevant skill.
4. Codex should read this project's `AGENTS.md`, then the external workflow
   repo's `AGENTS.md`, `CODEX.md`, and relevant `.claude/skills/*/SKILL.md`.
5. Codex should plan first, wait for your confirmation, execute, verify, and
   report.

## Default Starter Prompt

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
Read the relevant referee/editor rubrics first. Give me a plan before writing
the review.
```

### Run a data analysis

```text
Use the external workflow repo's data-analysis workflow to analyze
`data/mydata.csv`. First inspect the dataset and produce a Pre-Flight Report.
Wait for confirmation before writing scripts.
```

### Audit reproducibility

```text
Use the external workflow repo's audit-reproducibility workflow to compare
the numeric claims in `paper.tex` against the outputs from `scripts/`.
Flag unverifiable claims instead of guessing.
```

### Verify claims

```text
Use the external workflow repo's verify-claims workflow to check factual claims
in `draft.qmd` against this project's sources.
```

### Respond to referees

```text
Use the external workflow repo's respond-to-referees workflow to draft a
response letter from `referee_comments.md` and the revised manuscript. First
produce a concern map and wait for confirmation.
```

## Branch Maintenance

Keep the workflow repository maintainable:

```bash
cd /path/to/claude-code-my-workflow
git switch main
git pull
git switch codex-adaptation
git merge main
```

Use `main` for upstream sync and `codex-adaptation` for Codex-specific
adaptation.

