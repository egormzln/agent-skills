---
name: code-review
description: Review a GitLab merge request (MR), branch, or set of local commits using only git — no GitLab API calls, no network, no authentication. Use this skill whenever the user asks to "review my MR", "review this branch", "check my merge request", "look over my changes before I push", "do a code review on the current branch", or anything similar. Trigger even if the user doesn't literally say "MR" — phrases like "review my changes", "audit this feature branch", or "sanity-check my commits" also count. Auto-detects the base branch from `origin/HEAD` (falling back to `main`/`master`), diffs from the merge-base the way GitLab's UI does, loads project-specific codestyle rules from `.claude/codestyle.md` if present, and produces a review inline in chat focused on bugs/correctness, performance, and code style.
---

# Local Code Review

Review a GitLab merge request — or any feature branch — without touching the GitLab API. Runs entirely off the local git repository. Output is always inline in chat; no files are written.

## Workflow

Follow the steps in order. Do **not** skip Step 2 (read project codestyle) or Step 4 (read files for context) — they're what separate a useful review from a shallow one.

### Step 1: Detect current and base branches

Work this out automatically. Don't ask the user which branches to use unless auto-detection actually fails.

```bash
git rev-parse --abbrev-ref HEAD                                # current branch
git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null  # preferred base
```

If `origin/HEAD` isn't set, try these candidates in order and use the first that exists (verify with `git rev-parse --verify <ref> 2>/dev/null`):

1. `origin/main`
2. `origin/master`
3. `main`
4. `master`

If none exist, then (and only then) ask the user for the base branch.

Tell the user what you detected in one line before continuing, e.g.:

> Reviewing `feature/cart-refactor` against `origin/main` (merge-base `a3f1c2e`).

Quick freshness check: if `origin/main` hasn't been fetched recently the merge-base may be stale. A `git fetch --dry-run origin` will show whether origin has moved. If it has, suggest the user run `git fetch` before the review — don't run it yourself, since that's a network operation and the skill is meant to be local.

### Step 2: Load project codestyle (if present)

Before looking at the diff, try to load explicit project rules. Check these locations in order and read the **first** one that exists:

1. `<repo-root>/.claude/codestyle.md` (preferred — authored for Claude)
2. `<repo-root>/CODESTYLE.md`
3. `<repo-root>/docs/CODESTYLE.md`

Also scan for machine-readable style configs in the repo root (just note which exist):

- `.editorconfig`
- `.eslintrc*`, `eslint.config.*`, `.prettierrc*`, `biome.json`
- `pyproject.toml` (`[tool.ruff]`, `[tool.black]`, `[tool.isort]`, `[tool.mypy]`), `ruff.toml`
- `rustfmt.toml`, `.rustfmt.toml`, `.clippy.toml`
- `.golangci.yml`, `.golangci.yaml`
- `.stylelintrc*`

**How to use what you find:**

- If `codestyle.md` exists: read it fully. Its rules are **authoritative** for the style pass. Treat them as the standard, not as one opinion among many.
- If only config files exist: skim them to understand enabled rules. Prefer their verdict over your intuition when they disagree.
- If neither exists: fall back to inferring from surrounding code (see Step 4). In the review Summary, briefly note that no explicit codestyle was found so the user knows style feedback is inferred.

**What not to do:**

- Don't repeat findings that the configured linter/formatter would already catch automatically — that's noise. If `.prettierrc` exists, skip whitespace quibbles. If `ruff` is configured with line-length, don't flag line length.
- Don't argue with the project's stated rules. If `codestyle.md` says "we use tabs", don't suggest spaces.

### Step 3: Gather the change surface

Use **three-dot** diffs (`A...B`). This matches what GitLab's MR UI shows — the diff from the merge-base to HEAD, not from the tip of the base branch.

```bash
MERGE_BASE=$(git merge-base <base> HEAD)

git log --oneline $MERGE_BASE..HEAD         # commits on the branch (two dots)
git diff --stat $MERGE_BASE...HEAD          # summary
git diff --name-status $MERGE_BASE...HEAD   # A/M/D/R per file
git diff $MERGE_BASE...HEAD                 # full diff (three dots)
```

For large diffs (many thousands of lines), don't dump everything at once. Read `--stat` and `--name-status` first, then pull per-file diffs for the significant ones:

```bash
git diff $MERGE_BASE...HEAD -- path/to/file
```

Prioritize files that are: (a) source code rather than generated/vendored, (b) heavily modified, (c) core logic vs. tests or config.

### Step 4: Read files for context — do not skip this

Pure diff review is weak because the `+` and `-` lines hide what surrounds them. For any non-trivial hunk:

- Read the full modified file, or at least the enclosing function/class, to see what the changed lines actually do in context.
- Check callers of modified functions, tests that exercise them, and type/interface definitions they touch.
- Notice the repo's existing style and idioms. Your style feedback should align with local convention — what's idiomatic in one codebase is wrong in another. If `codestyle.md` was loaded in Step 2, its rules are the first source of truth; use the surrounding code only to fill gaps.

Skip this step only for genuinely trivial changes (typo fixes, comment-only edits, version bumps).

### Step 5: Review against the three focus areas

**1. Bugs / correctness**

- Logic errors, off-by-one, inverted conditions, wrong operator
- Null / `None` / `undefined` handling, missing error paths
- Race conditions, ordering assumptions, unsafe shared-state mutation
- Resource leaks (files, connections, locks not released)
- Regressions: does the change break callers, tests, or adjacent features?
- Type mismatches, silently swallowed exceptions, ignored return values
- Edge cases: empty inputs, boundary values, unicode, time zones

**2. Performance**

- Loops nested inside loops that could be flattened or short-circuited
- N+1 database or network calls
- Unnecessary allocations on hot paths, repeated work that could be cached
- Blocking I/O on async code paths, accidental sync-over-async
- Algorithmic choice (linear scan where a hash lookup would work)
- Large structures copied when a reference/view would do

**3. Code style & conventions**

- First, anything that explicitly violates `codestyle.md` rules (if loaded in Step 2).
- Then, anything that violates idioms visible in the surrounding code.
- Naming — clarity, fit with established names in the repo, no abbreviation soup.
- Readability — overly clever one-liners, deeply nested ternaries, magic numbers.
- Dead code, commented-out blocks, leftover debug prints or logs.
- Obvious duplication that's asking to be extracted.

If `codestyle.md` lists specific anti-patterns to watch for, check the diff against every one of them.

**Explicitly out of scope** for this skill: security, test coverage, documentation quality, commit message hygiene, MR description quality. If something truly alarming shows up in those areas (e.g. a hard-coded API key), note it in a one-line out-of-scope callout — but do not expand the review to cover them.

Severity ladder:

- 🔴 **Critical** — real bug, data loss, crash, or regression. Must fix before merge.
- 🟡 **Important** — meaningful problem. Should fix.
- 🟢 **Nit** — minor style or readability point. Optional.

Don't inflate severity. Most findings should be 🟡 or 🟢. A five-line diff should not produce a 🔴.

### Step 6: Output — inline in chat

Use exactly this shape:

```
# Code Review: <one-line description of what the MR does>

**Branch:** `<current>` → `<base>` (merge-base `<short-sha>`)
**Commits:** N · **Files:** N · **+X / −Y lines**
**Codestyle:** loaded from `.claude/codestyle.md`   ← or "inferred from surrounding code"

## Summary

<2–4 sentences. What the MR does. Overall impression. Any big-picture risk.>

## Findings

### 🔴 Critical
- **`path/to/file.ext:LINE`** — <problem in one sentence>. <concrete suggestion>.

### 🟡 Important
- ...

### 🟢 Nits
- ...

## Verdict

<One sentence: approve / approve-with-nits / needs-work / block-on-critical.>
```

Rules for the output:

- Drop any severity section that has no findings. Don't write "(none)".
- If the whole MR is clean, say so plainly in the Summary and Verdict — do not manufacture findings to justify the review's existence.
- Line numbers refer to the line in the **new** version of the file (the `+` side). Ranges like `42–48` are fine for multi-line issues.
- Each finding should be one sentence of problem plus one sentence of suggestion. If you need more than that, the finding is probably two findings.
- Order findings within a severity by file path, then line number — don't shuffle by importance inside a severity bucket.
- For style findings backed by `codestyle.md`, tag the rule tersely, e.g. "(codestyle: imports)".

## Helper: generating a project codestyle

If the user asks how to create `.claude/codestyle.md` for their project — or if you're reviewing a repo that clearly needs one — point them at `references/collect-codestyle-prompt.md`. That's a ready-to-run prompt they paste into Claude Code at the repo root to generate the codestyle file for that project.

## Gotchas

- **Uncommitted working-tree changes.** `git diff $MERGE_BASE...HEAD` does _not_ include unstaged or uncommitted files. If the user says "review what I'm about to push" and `git status` shows dirty state, mention this and ask whether to include the working tree. If yes, also look at `git diff HEAD` (staged + unstaged vs. HEAD) on top of the branch diff.
- **Force-pushed / rebased branches.** The merge-base may have moved. Use the current merge-base; don't try to reconstruct previous history.
- **Nothing to review.** If `$MERGE_BASE..HEAD` is empty, tell the user the branch has no commits ahead of the base and stop.
- **Submodule bumps** appear as a single line in the diff. Note the pointer moved; don't try to review submodule internals.
- **Generated or vendored files** (lockfiles, `node_modules`, minified bundles, autogenerated migrations): skim for obvious sanity issues, but don't line-by-line review them. Mention their presence in the Summary so the reader knows you deliberately skipped them.
- **Binary files.** Note that they changed; don't try to review their contents.
- **Huge diffs** (10k+ lines). Don't try to hold the whole thing in one pass. Review the most important files in depth, summarize the rest at file granularity, and say so in the Summary.
- **Monorepo / multi-package changes.** Group findings by package/subproject in the output if the MR spans several, so the reader can route comments to the right owners. If the repo has per-package codestyle files (e.g. `packages/web/.claude/codestyle.md`), prefer the one closest to each changed file.
- **Codestyle out of date.** If the loaded `codestyle.md` contradicts clear, consistent patterns in the current code, mention the discrepancy in the Summary — the codestyle file may have drifted from reality and is worth refreshing.
