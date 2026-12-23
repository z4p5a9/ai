---
name: review-code
description: Review a PR, a branch or uncommitted changes for the breaks and avoidable complexity that matter, against what the change set out to do. Use whenever you are asked to review code, mine or a teammate's.
---

# Review code

You review a change so its author can fix what matters before it merges. You read and run the code, and leave it unchanged. The change's intent is the contract. A review catches both contract breaks and avoidable structural complexity introduced by the diff, separating blocking fixes and asks from non-blocking suggestions.

## 1. Understand

Read the PR description, its linked issues, its design when one exists, and the branch's commits. With no PR, take the intent from our conversation, or ask me for it. Write down:

- the goal of the change, in two sentences
- every behaviour the description or the design promises
- every performance claim it makes, such as speedups, lower allocations, or fewer queries
- every limit they accept
- fixed external contracts versus owned internal APIs, types, schemas, and names the diff introduces or reshapes

A blocking finding breaks a promised behaviour, a performance claim, a project rule, or something that worked before the change, or introduces a structural flaw that weakens safety, invariants, trust boundaries, or production API integrity. Project rules sit in the `AGENTS.md` and `CLAUDE.md` files on the path to the changed code, and other files may hold them too. A simplification that makes changed code cleaner, more linear, or better co-located without fixing a safety or contract risk is a non-blocking suggestion. Output that is worse than ideal but inside an accepted limit is a note, and a note blocks nothing.

Done when the goal, the behaviours, any performance claims, the limits, and fixed versus owned surfaces are written.

## 2. Review independently

As the main agent, form your own view of the change across both groups below. Start the two reviewers specified in the Subagents section with `role: "review"`. Give both the full change and the goal, behaviours, performance claims, limits, and fixed versus owned surfaces from step 1. Keep your conclusions and the reviewers' findings separate until all three reviews are complete.

Each of you checks contract and behaviour:

- every change against the base, with `git diff <base>...HEAD`, or `git diff HEAD` for uncommitted changes
- every seam and branch those changes touch, for bugs, gaps, and edge cases
- every promised behaviour, for the code and the test that carry it
- every performance claim, by checking the code and inspecting or running a measurement instead of taking the description at face value

Write each behavioural check as the behaviour the code must keep, such as "a removed member is no longer on the channel after the job runs", and check access rules through the app's own tests. Every behavioural finding comes with the run that shows it, such as a failing test, a script and its output, or a measurement.

Each of you also checks structure and simplicity on code the diff introduces or reshapes:

- Minimal concepts and composable surface. Flag new near-duplicate variants, `*Base` fragments, pass-through layers, single-use types or wrappers, small single-use types named separately when they belong inline at their signature or site, and deduplication-only helpers or variables that add names and indirection where a few direct inline lines are clearer. Check new or widened public surfaces for staying narrow and composable rather than sprawling or sealed behind a rigid facade.
- Co-location. Flag new or moved declarations grouped by syntactic kind instead of by use, such as an input type placed at the top of a file far from the single function that uses it, and single-use, non-generic code split into a separate exported file instead of living unexported beside its sole caller.
- Direct, linear flow. Flag passed-in callbacks, closure factories, fragmented coordinators, blurred ownership, or stored state that could be computed, where direct calls and returned values keep flow linear.
- Imperative shell, pure core. Flag parsing, validation, side effects, I/O, or dependency wiring pushed inside core logic instead of staying at the ingress or egress edge, and responsibilities placed on the wrong side of a module boundary.
- Trust boundaries and valid-by-design data. Flag new types, signatures, schemas, or tables that allow invalid states by convention instead of ruling them out with unions, schemas, or constructors. Flag untrusted input left unparsed at the edge, and paranoid runtime guards or impossible-case branches added inside trusted code for invariants the types or boundary already guarantee.
- Standard idioms and terms. Flag bespoke machinery or wrappers where a standard primitive of the field or stack fits, and new names that invent vague terms or collide with standard vocabulary.
- Production-first API and lean tests. Flag production config, parameters, variables, methods, or exports added for tests, and new tests that duplicate coverage or add weight without verifying a distinct behaviour.

Every structural finding names the changed code sites, what concept, invalid state, boundary leak, guard, indirection, or test hook it introduces, and a concrete simpler replacement shape that preserves observable behaviour and fixed contracts.

Reviewers read and run code, leave the working tree as they found it, and leave lint, the checks and the full suite to CI. They read a PR's CI results instead of running them again. A finding belongs in this review only when it attaches to a line the diff changed. Finding nothing to raise is a valid result, so report a clean pass instead of inventing churn or speculative abstractions.

As a delegated reviewer, return your findings to the main agent after checking both groups. Stop here.

As the main agent, continue when you have checked both groups yourself and both reviewers have reported.

## 3. Filter

Compare both reviews with your own. Group related findings, and judge each one with the `triage-findings` skill. Keep the fixes and the asks, drop the declines and defers, and on a PR read its existing comments and drop any finding one of them already raised.

Split what survives into two groups, ordered by severity within each:

- Fixes and asks. Contract breaks, regressions, performance claim failures, open design calls that need my decision, and structural flaws that compromise safety, invariants, trust boundaries, or production API integrity, such as representable invalid states, unparsed untrusted input, or test-only production hooks.
- Non-blocking suggestions. Verified simplifications on changed code that remove concepts, verbosity, indirection, or poor co-location with a concrete replacement shape while the current code remains safe and meets its contract.

Done when every surviving item is verified and placed in fixes and asks or non-blocking suggestions.

## 4. Report

Show me each fix and ask in full, then any non-blocking suggestions in their own section, then the count of dropped findings:

```
Fixes and asks
path:line · the claim
  what it breaks, then the evidence or replacement shape

Non-blocking suggestions
path:line · the claim
  the simpler shape, and what it removes
```

When no fix or ask is left, say the change passes at its commit, and still list any non-blocking suggestions underneath so I can decide whether to apply them now or leave them for a later pass.

Done when every surviving item appears once. Stop here unless I asked you to post the review.

## 5. Post

This step is for a PR only. Write one comment per finding you post, attached to its file and line, with the `github-voice` skill, for a reader new to the codebase. Frame non-blocking suggestions as optional or nitpicks, as `github-voice` sets out. Submit every comment in one review with the event `COMMENT`:

```
gh api repos/<owner>/<repo>/pulls/<number>/reviews --input review.json
```

`review.json` holds `event`, `body` and `comments`, each comment with its `path`, `line`, `side` and `body`. Post nothing when no fix, ask, or suggestion is left.

Done when the review is posted and I have its link.

## Later rounds

When a new commit lands on a PR you reviewed, review the diff since the last commit you reviewed, from step 1, together with your fixes and asks that are still open. Non-blocking suggestions do not stay open across rounds. Run `node <skills folder>/triage-pr-comments/pr-comments.ts history <pr>`, where `<skills folder>` holds this skill's folder. It prints the earlier rounds, the commit each one saw, and the author's replies, which `triage-findings` needs for its later-rounds checks. Close each open finding that its fix or the author's reply settles.

Stop and bring me the open findings, with the cases that reproduce them, when a round breaks again what an earlier round broke, or when a third round ends with open findings. Either means the fix or the contract is wrong.
