# Using This Workflow With Codex

This repository ships a mature Claude Code workflow for academic work. Codex can
use the same research assets, templates, scripts, and review rubrics, but the
Claude Code runtime pieces do not automatically execute in Codex.

## What Carries Over Directly

- Project structure in `CLAUDE.md`
- Templates in `templates/`
- Academic rules and rubrics in `.claude/rules/`
- Reviewer checklists in `.claude/agents/`
- Task workflows in `.claude/skills/*/SKILL.md`
- Shell/Python/R scripts in `scripts/`
- Quality reports and audit trails in `quality_reports/`

## What Is Claude Code Specific

These files are useful references, but Codex does not activate them as runtime
configuration:

- `.claude/settings.json`
- `.claude/hooks/`
- `.claude/scripts/statusline.sh`
- Slash-command invocation such as `/create-lecture` or `/review-paper`
- Claude Code agent orchestration through `Task`
- Claude Code permission modes such as `bypassPermissions`

Do not copy the permissions model from `.claude/settings.json` into Codex.
Codex uses its own sandbox, approval, and tool-permission system.

## Recommended First Session In Codex

After cloning the repository, ask Codex to orient itself with a prompt like:

```text
I am adapting this academic workflow repository for my project.
Please read AGENTS.md, CODEX.md, CLAUDE.md, and the relevant .claude/rules files.
Summarize the project conventions, identify what needs customization, and wait
for my approval before editing.
```

Then customize the project identity and research conventions:

- `CLAUDE.md`: project name, institution, current project state, Beamer
  environments, Quarto CSS classes.
- `.claude/rules/knowledge-base-template.md`: notation, applications, and
  project-specific design principles.
- `.claude/agents/domain-reviewer.md`: discipline-specific review criteria.
- `.claude/WORKFLOW_QUICK_REF.md`: non-negotiables, preferences, and tolerance
  thresholds.

## Translating Slash Commands To Codex Requests

Codex does not receive the repository's Claude slash commands automatically.
Use natural-language requests that point to the workflow file:

| Claude-style command | Codex request |
| --- | --- |
| `/create-lecture Topic` | "Follow `.claude/skills/create-lecture/SKILL.md` to create a lecture on Topic." |
| `/data-analysis data/file.csv` | "Follow `.claude/skills/data-analysis/SKILL.md` to analyze `data/file.csv`." |
| `/review-paper paper.tex --peer AER` | "Use the review-paper workflow and peer-review rubrics to review `paper.tex` for AER." |
| `/audit-reproducibility paper.tex` | "Audit reproducibility by comparing `paper.tex` claims to code outputs." |
| `/verify-claims draft.qmd` | "Verify factual claims in `draft.qmd` against the provided sources." |
| `/respond-to-referees comments.md` | "Use the response-to-referees workflow to draft a response from `comments.md`." |
| `/commit` | "Run the commit workflow checks, then commit these changes if they pass." |

For repeat use, copy `templates/codex-task-prompt.md` and fill in the task,
inputs, workflow file, expected outputs, and verification checks.

## Codex Working Pattern

For substantial tasks, Codex should:

1. Read `AGENTS.md` and the task-relevant workflow file under `.claude/skills/`.
2. Read only the rules and agent rubrics relevant to the task.
3. Produce a short plan and wait for approval when the task changes files or the
   requirements are ambiguous.
4. Implement in small, reviewable steps.
5. Run the narrowest relevant verification checks.
6. Report changed files, verification results, and any residual risk.

## Suggested Minimal Checks

Use these as defaults, adapting to the task:

```bash
./scripts/validate-setup.sh
./scripts/check-palette-sync.sh
./scripts/check-surface-sync.sh
python3 scripts/quality_score.py <changed-file>
```

For R work, prefer the repository pipeline entrypoint when available:

```bash
Rscript scripts/R/00_run_all.R
```

For Quarto work, render from the repository root:

```bash
quarto render Quarto/<file>.qmd
```

For Beamer work, use the XeLaTeX/BibTeX sequence documented in `CLAUDE.md`.

## Maintenance Advice

Keep Codex support as a thin compatibility layer. Avoid rewriting `.claude/`
unless you intend to diverge from upstream Claude Code support. The safest
long-term pattern is:

- Leave Claude Code assets intact.
- Add Codex-facing guidance in `AGENTS.md`, `CODEX.md`, and templates.
- Make workflow-specific improvements inside `.claude/skills/` only when they
  benefit both Claude Code and Codex users.

