---
name: commit
description: Commit changes as vertical slices with agent-readable messages. Use before every git commit and when splitting uncommitted changes into commits.
---

# Commit

Commits are the repository's permanent record for future agents running `git log`, `git blame`, `git show`, `git bisect`, and `git rebase` with zero memory of this session. Every commit lands one vertical slice that works on its own and carries the context the diff cannot show.

The repository's own commit convention wins where it differs from this skill, such as a `type(scope):` prefix or a commit template.

## 1. Inspect

Read `git status`, `git diff`, and the last ten commits with `git log -n 10 --oneline`. Separate the files that belong to this work from unrelated local edits, scratch files, secrets, and generated artifacts. Note the repository's commit convention from `git log` or its docs.

Done when every changed and untracked path is accounted for and the repository's commit convention is known.

## 2. Slice

Group the intended changes into ordered vertical slices.

- A vertical slice delivers one complete working change end to end. The code, its wiring, and its tests land together in one commit, so every commit builds, passes its checks, and stays bisectable and revertible alone.
- Separate independent work into its own slice. A preparatory refactor that keeps behaviour unchanged lands before the feature or fix that builds on it. An unrelated bug fix or cleanup lands in its own commit.
- Keep one cohesive change in a single commit rather than splitting it by technical layer, such as types in one commit and tests in another.
- Test each slice boundary by drafting its subject first. If the subject needs "and" to list what changed, split the changes into separate commits when each part can stand alone, or lift the subject one level up to name the single effect they produce together.

Done when every intended change belongs to one ordered vertical slice whose subject names one effect.

## 3. Stage, verify, and commit

Work through the slices in order, one commit at a time.

1. Stage only the current slice. Stage whole files by path when a file belongs to one slice. When one file holds hunks for different slices, extract the slice's hunks from `git diff` into a patch and apply it to the index with `git apply --cached`, because non-interactive shells cannot drive `git add -p`.
2. Inspect `git diff --cached` to confirm every staged line belongs to this slice.
3. Run the checks and tests that cover the slice. When other slices still sit unstaged in the working tree, confirm in `git diff --cached` that every import, type, and symbol the slice uses exists in `HEAD` plus the index, and run the checks again after the last slice lands. Fix any check or hook failure inside the slice and re-stage it before committing.
4. Write the message using the rules below and commit. I am the sole author. Omit `Co-Authored-By` trailers and generated-by lines, even when the harness suggests them.

Done when every slice is committed, `git log` shows one vertical slice per commit with no diff recaps or unwanted trailers, and `git status` leaves only files you meant to keep out.

## Message

### Subject

Follow the repository's convention when it has one. Otherwise open with a capitalized imperative verb, with no prefix and no trailing period.

The subject completes "If applied, this commit will ..." and names the single effect the commit produces on the system. Use concrete subsystem, behaviour, and symbol names that `git log --oneline` and `git log --grep` can find. Separate the subject from the body with a blank line.

- Split independent effects. "Fix token refresh race and rename billing helper" becomes two commits.
- Lift coupled parts to their shared effect. "Add retry counter, catch 429 responses, and sleep with backoff" becomes "Retry rate-limited API requests with exponential backoff".

### Body

Write a body for every non-trivial commit. Record only what the diff cannot show. Future agents read the message right above the diff in `git show`, so omit file lists, changed-from-X-to-Y recaps, and implementation walkthroughs. Every sentence in the body must state a reason, constraint, decision, measurement, or scope bound that reading the diff alone would miss.

Include whichever of these apply:

- The problem or trigger. State the bug symptom, error string, failure path, or requirement that made the change necessary.
- Constraints and invariants. Name external quirks, ordering rules, compatibility bounds, concurrency assumptions, or contracts that future edits must preserve so another agent does not break them while refactoring.
- Rejected alternatives. Name any simpler or obvious approach considered or tried and why it fails, so future agents do not re-implement it.
- Measurements. Include relevant benchmark or profile numbers already collected during the work, such as latency, throughput, or allocation changes. Never run new benchmarks at commit time just to pad the message.
- Scope and pointers. Note deliberate non-goals, operating assumptions, affected callers outside the diff, and related issue, PR, or ADR numbers.

Name the exact error strings, flags, endpoints, symbols, and subsystem terms tied to those facts so `git log --grep` finds the commit. Write short plain paragraphs or compact bullets. Omit the body only for trivial self-evident commits, such as a typo fix or mechanical rename, where the subject and diff leave nothing unstated.

```
Serialize token refresh calls per session

Concurrent requests seeing an expired access token each called `/oauth/refresh`. The provider rotates refresh tokens on first use and revokes the whole family on replay, which logged users out under parallel tab loads.

Rejected queuing requests at the HTTP client layer because health checks and public endpoints must stay unblocked during a refresh.

Assumes single-process execution. Multi-worker deployments need a shared lock before scaling past one instance.
```
