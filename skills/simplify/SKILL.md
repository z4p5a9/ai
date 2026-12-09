---
name: simplify
description: Simplify existing code into a smaller, linear design with the same behaviour, unrepresentable invalid states, and standard idioms. Use only when I or another skill explicitly asks to simplify code.
---

# Simplify

A simplification steps back from existing code, sends it to Neon, Fable, and Astra to find structural ways to achieve the same behaviour with less code, sets concrete targets against the current baseline, and applies the approved moves with Opus before checking every target. Leave every file as you found it until I choose which moves to apply.

## 1. Map and bound

Identify the exact code to simplify from my request or the current conversation context. Never assume a default target such as the git diff. Ask me first when neither the request nor the conversation names the target, or when an essential constraint is missing.

Read the target code and trace how data, state, and ownership flow through it end to end. Gather what a fresh agent with no thread history needs to inspect the code on its own:

- the exact paths, symbols, or diff in scope, together with the callers and boundaries they touch
- the baseline footprint, meaning file count, line count, and the moving parts currently carrying the flow
- the observable behaviours the code must preserve
- the real constraints that bind it and the verification command that proves behaviour holds

Keep the framing neutral. State what the code does and which constraints hold, and leave out why the current shape was chosen so subagents do not anchor on it.

Start step 2 right away when the target, behaviours, and constraints are clear.

Done when the target comes from my request or context, the baseline footprint is recorded, and the neutral brief holds everything a fresh agent needs without this thread.

## 2. Fan out

Start three read-only subagents in parallel, one each on Neon, Fable, and Astra. Give every subagent the neutral brief from step 1 and ask it to propose structural rewrites or refactors that preserve every observable behaviour with less code and fewer moving parts across four lenses:

- Linear flow and single ownership. Trace how state and control move end to end, collapse fragmented coordinators, callback plumbing, and synced state mirrors into one clear owner and one-way flow, and compute derived state instead of storing copies.
- Impossible invalid states by design. Replace flag bags, nullable pairs, loose strings, and repeated runtime guards with types, unions, schemas, constructors, or boundaries that express only valid states, and name every guard and branch the new shape deletes.
- Veteran idioms and platform primitives. Restate what the code does in plain verbs, compare it against how an experienced practitioner solves the same problem in this stack, and replace bespoke machinery or custom wrappers with standard primitives and patterns.
- Clean boundaries and zero test pollution. Place protocols and responsibilities on the side of each module or package boundary that owns them, remove pass-through layers and speculative abstractions, and strip production hooks or injections that exist only for tests.

Ask each subagent to spell out the concrete replacement shape for every proposal, confirm how it preserves observable behaviour, and state what disappears in files, moving parts, guards, or lines.

Done when Neon, Fable, and Astra have all reported concrete proposals across all four lenses.

## 3. Verify and curate

Treat every subagent proposal as a hypothesis. Check every claim about callers, APIs, types, constraints, and behaviour against primary sources in the codebase.

Drop misreads, proposals that break a real behaviour or constraint, defensive guards or speculative abstractions added by subagents, and refactors that add net code or indirection without a clear structural payoff.

Cluster surviving moves by idea rather than by model, and tag each move with the models that raised it. Keep a sharp insight from one model alongside moves where models converged. Fold related moves that point at the same root change into one coherent slice, and order the slices from highest-leverage structural change down to local cleanup.

Set measurable targets for the plan against the step 1 baseline, such as net reduction in lines, files, or moving parts, the exact guards, flags, or wrappers to eliminate, the intended boundary direction, and the verification command staying green.

Done when every kept move is verified against the codebase, every dropped move has a reason, surviving moves are ordered into coherent slices, and measurable targets are set against the baseline.

## 4. Present

Write the synthesis so every point stands on its own without context from the subagent threads:

- Open with your recommended path and why, or the distinct options with your pick first when valid moves trade off against each other.
- Lay out the ordered moves with model tags, the concrete replacement shape, what each move deletes, and any behaviour or test impact.
- Show the baseline beside the concrete targets to check after execution.
- Name any open trade-offs framed as concrete calls for me.
- Note any recurring subagent proposal you dropped after verification so I know it was checked.

Stop here and wait for my decision before changing anything.

Done when the recommended plan, its targets against the baseline, its model-attributed moves, and any calls for me are shown, and no files have changed.

## 5. Apply and verify

Run this step only after I approve the plan or a subset of its moves. Adjust the targets to match the approved moves when I pick a subset.

Delegate implementation of the approved moves to Opus with the exact replacement shapes, constraints, and targets. Keep tests aligned with the simplified shape instead of reintroducing test-only hooks into production types.

Review the resulting diff against the approved plan and run the verification command from step 1. Measure the updated code against the step 1 baseline and check every target in a compact table with baseline, target, actual, and hit or missed.

When a target misses or regresses, such as net lines growing or a targeted guard surviving, fix it before reporting when the fix stays inside the approved moves, or flag it plainly as a trade-off.

Keep this to a single pass. Note any newly exposed simplification seam the refactor uncovered so I can decide whether to run another pass.

Done when every approved move is implemented, the verification command passes, every target is checked against the baseline in the report, and any newly exposed seam is noted.
