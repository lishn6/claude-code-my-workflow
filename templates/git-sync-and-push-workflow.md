# Git Sync And Push Workflow

Use this guide to maintain your Codex adaptation branch while still keeping the
original author's updates easy to import.

## Branch And Remote Model

Recommended branch roles:

- `main`: keep close to the original project. Use it to receive upstream updates.
- `codex-adaptation`: keep your Codex-specific guides, templates, and personal
  workflow adjustments here.

Recommended remote roles:

- `origin`: your GitHub repository, for example
  `https://github.com/lishn6/claude-code-my-workflow.git`.
- `upstream`: the original author's repository, if different from your fork.

If your repository is itself the canonical repo you want to track, you may only
need `origin`. If you forked another author's repo, add `upstream` once.

## First-Time Remote Check

From the workflow repository:

```bash
git remote -v
```

If you see only `origin`, and you also want to track an original upstream repo,
add it:

```bash
git remote add upstream https://github.com/ORIGINAL_AUTHOR/claude-code-my-workflow.git
git fetch upstream
```

Check again:

```bash
git remote -v
```

You should see something like:

```text
origin    https://github.com/YOUR_USERNAME/claude-code-my-workflow.git (fetch)
origin    https://github.com/YOUR_USERNAME/claude-code-my-workflow.git (push)
upstream  https://github.com/ORIGINAL_AUTHOR/claude-code-my-workflow.git (fetch)
upstream  https://github.com/ORIGINAL_AUTHOR/claude-code-my-workflow.git (push)
```

## 1. Load The Author's Updates Into Local

Use this when the original project has changed and you want to bring those
updates into your local repository.

### A. Make sure your working tree is clean

```bash
git status
```

If there are uncommitted changes, commit them or ask Codex what to do before
syncing. Do not run destructive cleanup commands casually.

### B. Update `main`

If your `origin/main` already tracks the author's latest version:

```bash
git switch main
git pull
```

If you use a separate `upstream` remote for the original author:

```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

This keeps your `main` current and makes GitHub show the latest upstream state.

### C. Bring `main` into `codex-adaptation`

After `main` is up to date:

```bash
git switch codex-adaptation
git merge main
```

If there are conflicts, stop and resolve them carefully. In this repository,
conflicts are most likely in documentation files such as `README.md` or
templates. Ask Codex to inspect the conflict before choosing either side.

After resolving conflicts:

```bash
git status
git add <resolved-file-1> <resolved-file-2>
git commit
git push
```

Use `git rebase main` only if you are comfortable rewriting local branch
history. For a simple long-lived personal branch, `git merge main` is usually
easier and safer.

## 2. Submit Local Updates To GitHub

Use this when you changed files locally and want those changes on GitHub.

### A. Confirm the branch

For Codex-specific changes, work on `codex-adaptation`:

```bash
git branch --show-current
```

If needed:

```bash
git switch codex-adaptation
```

Avoid putting personal Codex changes directly on `main`.

### B. Inspect changes

```bash
git status
git diff
```

For staged changes:

```bash
git diff --cached
```

### C. Stage specific files

Stage only the files that belong to the change:

```bash
git add path/to/file1 path/to/file2
```

Avoid broad staging such as `git add -A` unless you have inspected every changed
file and intentionally want all of them in the commit.

### D. Commit

Use a concise message that explains the purpose:

```bash
git commit -m "Add Codex workflow documentation"
```

### E. Push

If the branch already tracks GitHub:

```bash
git push
```

If this is the first push for a new branch:

```bash
git push -u origin codex-adaptation
```

## Common Scenarios

### Scenario A: I only want to sync author updates

```bash
git status
git switch main
git pull
git switch codex-adaptation
git merge main
git push
```

If you track a separate upstream remote, replace the `git pull` step with:

```bash
git fetch upstream
git merge upstream/main
git push origin main
```

### Scenario B: I changed Codex documentation and want to upload it

```bash
git switch codex-adaptation
git status
git diff
git add AGENTS.md CODEX.md templates/example.md
git commit -m "Update Codex workflow docs"
git push
```

Adjust the file list and commit message to match the actual change.

### Scenario C: I accidentally changed files on `main`

Do not panic, and do not run destructive commands first.

Check what changed:

```bash
git status
git diff
```

If the changes are not committed yet and they belong on `codex-adaptation`, ask
Codex to help move the work safely. The usual safe pattern is to create or
switch to the correct branch while keeping the working tree, then commit there:

```bash
git switch codex-adaptation
```

If Git refuses because the switch would overwrite files, stop and ask for help.

### Scenario D: I want to open a Pull Request

Only open a PR if you want to merge `codex-adaptation` into `main` or propose
changes to another repository.

For the long-lived personal branch strategy, you usually do not need a PR.
Keeping `codex-adaptation` as a separate branch is enough.

## Safety Rules

- Keep `main` clean and easy to sync.
- Put Codex-specific work on `codex-adaptation`.
- Commit before syncing if you have meaningful local work.
- Stage specific files, not everything by habit.
- Do not force-push unless you know exactly why.
- Do not use `git reset --hard`, `git clean`, or checkout-overwrite commands
  just to "fix" confusion. Inspect first and ask Codex for a safe path.

