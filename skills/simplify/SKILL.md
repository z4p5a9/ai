---
name: simplify
description: Simplify existing code into a smaller, linear design with the same behaviour, unrepresentable invalid states, and standard idioms. Use only when I or another skill explicitly asks to simplify code.
---

# Simplify

Find a simpler structure that preserves observable behaviour. Set concrete targets against the current baseline and check every target after implementation. Leave every file as you found it until I choose which moves to apply.

## 1. Map and bound

Identify the exact code to simplify from my request or the current conversation context. Never assume a default target such as the git diff. Ask me first when neither the request nor the conversation names the target, or when an essential constraint is missing.

Read the target code and trace how data, state, and ownership flow through it end to end. Gather what a fresh agent with no thread history needs to inspect the code on its own:

- the exact paths, symbols, or diff in scope, together with the callers and boundaries they touch
- the baseline footprint, meaning file count, line count, exported surface and named types, and the moving parts currently carrying the flow
- the observable behaviours the code must preserve
- the real constraints that bind it, separating fixed external contracts from owned internal APIs, schemas, wire shapes, and names that can change, plus the verification command that proves behaviour holds

Form your own proposal for what to simplify and why. Keep it separate from the neutral brief. State what the code does and which constraints hold, and leave out why the current shape was chosen so subagents do not anchor on it.

Done when the target comes from my request or context, the baseline footprint is recorded, fixed contracts are separated from owned changeable surfaces, you have an initial proposal, and the neutral brief holds everything a fresh agent needs without this thread.

## 2. Fan out

Start three fresh read-only subagents in parallel, one each on Neon, Fable, and Astra, even when you run on one of those models. Skip this step and run one pass yourself across these lenses only when I explicitly ask for a quick pass. Give every subagent the neutral brief from step 1 and ask it to propose structural rewrites or refactors that preserve every observable behaviour with less code and fewer moving parts across these lenses:

- Minimal concepts and composable surface. Collapse near-duplicate variants, intermediate wrappers, `*Base` fragments, pass-through layers, and single-use types or helpers into the fewest concrete concepts, so every named thing is specific and earns its cognitive load. Inline small single-use types at their signature or site instead of naming them separately. Keep each file, module, or package's public surface narrow and obvious while exposing the orthogonal primitives callers need to compose cleanly rather than sealing everything behind a rigid facade. Reduce code by removing concepts, branches, and moving parts, preferring a few direct inline lines over extracting a helper, variable, or shared fragment just to deduplicate code.
- Co-location. Move single-use, non-generic types, helpers, or modules out of separate files into the file that owns and uses them so they sit in context and no longer need to be exported. Inside a file, group declarations beside the code that uses or composes them, such as placing an input type right next to its function instead of stacking every type at the top.
- Direct, linear flow. Prefer direct calls, returned values, and natural composition over passed-in callbacks, closure factories, and fragmented coordinators. Keep one clear owner, one-way flow, and computed derived state, reserving callbacks for genuine boundaries such as declarative handlers or standard language primitives.
- Imperative shell, pure core. Push parsing, validation, side effects, I/O, and dependency wiring to the ingress and egress edges, and place responsibilities on the side of each module boundary that owns them.
- Trust boundaries and valid-by-design data. Defend and parse untrusted input once at the edge into types, unions, schemas, or constructors that make invalid states unrepresentable. Inside that boundary, trust owned data and delete paranoid guards and impossible-case branches, naming every guard removed.
- Standard idioms and terms. Restate what the code does in plain verbs, then replace bespoke machinery, custom wrappers, and invented or vague terms with the standard primitives, patterns, and terminology of the field and stack.
- Production-first API and lean tests. Keep production design, config, parameters, variables, methods, and exports free of anything added for testing. Tests adapt to the production API, never the reverse, and drop tests that duplicate coverage or add little value for their weight.

Ask each subagent to spell out the concrete replacement shape for every proposal, confirm how it preserves observable behaviour, note any owned API, schema, or naming changes it implies, and state what disappears in files, named types, exports, moving parts, guards, or lines. Tell it that finding nothing worth simplifying is a valid result, and to say so rather than invent churn.

Done when Neon, Fable, and Astra have all reported across these lenses, with concrete proposals or an explicit finding that none are worth making.

## 3. Verify and curate

Compare the three proposals with your own. Check every claim about callers, APIs, types, constraints, and behaviour against primary sources in the codebase.

Drop misreads, proposals that break a real behaviour or constraint, defensive guards or speculative abstractions added by subagents, deduplication-only extractions that trade direct inline lines for extra helpers, variables, or indirection, and refactors that add net code or indirection without a clear structural payoff.

Cluster surviving moves by idea rather than by model, and tag each move with the models that raised it. Keep a sharp insight from one model alongside moves where models converged. Fold related moves that point at the same root change into one coherent slice, and order the slices from highest-leverage structural change down to local cleanup.

Set measurable targets for the plan against the step 1 baseline, such as net reduction in concepts, exports, named types, moving parts, files, or lines, the exact guards, flags, or wrappers to eliminate, the intended boundary direction, and the verification command staying green.

When no move survives verification, stop with an empty list instead of padding one.

Done when every kept move is verified against the codebase, every dropped move has a reason, surviving moves are ordered into coherent slices, and measurable targets are set against the baseline.

## 4. Present

Write the synthesis so every point stands on its own without context from the subagent threads:

- Open with your recommended path and why, or the distinct options with your pick first when valid moves trade off against each other.
- Lay out the ordered moves with model tags, the concrete replacement shape, what each move deletes, and any behaviour or test impact.
- Show the baseline beside the concrete targets to check after execution.
- Name any open trade-offs framed as concrete calls for me.
- Note any recurring subagent proposal you dropped after verification so I know it was checked.

When nothing survived step 3, say that no simplification is worth making, note any recurring subagent proposal you dropped, and stop.

Stop here and wait for my decision before changing anything.

Done when the recommended plan, its targets against the baseline, its model-attributed moves, and any calls for me are shown, and no files have changed.

## 5. Apply and verify

Run this step only after I approve the plan or a subset of its moves. Adjust the targets to match the approved moves when I pick a subset.

Implement the approved moves yourself, following the agreed replacement shapes, constraints and targets. Adapt tests to the simplified production shape instead of keeping or adding test-only config, parameters, variables, methods, or exports in production code.

Review the resulting diff against the approved plan and run the verification command from step 1. Measure the updated code against the step 1 baseline and check every target in a compact table with baseline, target, actual, and hit or missed.

When a target misses or regresses, such as net lines growing or a targeted guard surviving, fix it before reporting when the fix stays inside the approved moves, or flag it plainly as a trade-off.

Keep this to a single pass. Note any newly exposed simplification seam the refactor uncovered so I can decide whether to run another pass.

Done when every approved move is implemented, the verification command passes, every target is checked against the baseline in the report, and any newly exposed seam is noted.
