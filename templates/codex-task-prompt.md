# Codex Task Prompt Template

Use this template when asking Codex to run one of the academic workflows from
this repository.

```text
Task:
[Describe the goal in one or two sentences.]

Workflow to follow:
[Path to the relevant workflow, e.g. .claude/skills/data-analysis/SKILL.md]

Inputs:
- [File or directory 1]
- [File or directory 2]

Relevant rules or rubrics:
- [Optional: .claude/rules/...]
- [Optional: .claude/agents/...]

Expected outputs:
- [File, report, slide deck, code, or chat summary]

Constraints:
- [What must not change]
- [Style, format, tolerance, or citation requirements]

Verification:
- [Command or manual check 1]
- [Command or manual check 2]

Before editing:
Please summarize your plan, the files you will inspect, the files you expect to
change, and the verification checks you will run. Wait for my approval.
```

