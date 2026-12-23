---
name: surface
description: Show a unit's full public surface, realistic call sites, export accounting, and design critique in chat.
disable-model-invocation: true
---

# Surface

Show a unit of software from the outside before building it, or inspect an existing unit's external contract. Render the unit faithfully as currently proposed or implemented, exercise it in realistic call sites, account for every exposed piece, and critique what shows up. Respond in chat only and leave every file as you found it.

## 1. Ground

Identify the unit in scope from my request, our conversation, or the existing code I point to. Ask only when the target is missing or an essential constraint is unsettled.

Read the codebase around the unit, including neighbouring modules, existing callers it will sit beside, shared types, error and configuration conventions, and `.wiki/GLOSSARY.md` and `.wiki/adr/` when they exist. For an existing unit, read its public entrypoint and every file whose exports it exposes. Match the contract format to the unit's medium, such as a code module or package, an HTTP or RPC API, a CLI, or a UI component or hook.

Done when the target is clear, its neighbouring code, conventions, glossary, and ADRs have been read, and you know every piece the unit exposes today or as currently proposed.

## 2. Render the surface

Show the complete public surface in the target medium's real syntax, omitting implementation bodies. Include every exported symbol, signature, type, error, event, constant, option, and config shape a caller can see or import, along with every supporting type referenced by a public signature, with no ellipses or omitted members. For non-code boundaries, show the full native contract, such as routes with request, response, and error schemas for HTTP or RPC, commands with flags, environment variables, output shape, and exit codes for a CLI, or props, slots, events, and context for a UI unit.

Render the design faithfully as currently proposed or implemented, even where you already spot flaws. Hold every proposed change for step 5 so I see the real current shape first.

Done when a caller could write code against this block alone without guessing a missing export, option, or type.

## 3. Show it in action

Write realistic call sites against the actual codebase, using real imports, real domain names, and real neighbouring modules rather than placeholders. Cover every flow that applies to this unit and skip only flows that do not exist for it:

- Setup and wiring. How a caller configures, initializes, and plugs the unit into the surrounding app or runtime, including defaults and cleanup when applicable.
- Primary flow. The main production use case end to end.
- Self-composition. How primitives from the unit compose with each other across multi-step flows, such as validating or parsing before executing, building before running, or subscribing and tearing down.
- External composition. How the unit sits beside and exchanges data or control with neighbouring modules or framework primitives in this codebase.
- Failure and recovery. How each failure mode surfaces, whether thrown, returned as a result union, typed in an error channel, or mapped to a status or exit code, and how a caller handles or recovers from it.
- Misuse. One or two plausible wrong calls, such as incompatible options, out-of-order steps, or missing required state, noting whether the type system rejects them at compile time or a boundary catches them at runtime.

When the unit exposes an extension point, hook, or plugin interface, show at least two distinct callers or implementations so its generality is visible.

Done when every applicable flow appears in realistic codebase code and every call site relies only on what step 2 exposed.

## 4. Account for every export

Map every exported symbol, method, config option, and dependency parameter from step 2 to the production flow in step 3 that uses it, or name its real production caller when a flow was left out for brevity. Keep this compact, as a short table or grouped list, so it scans quickly.

Flag every item unexercised by production callers as suspect, including test-only hooks, injected clocks or mocks, speculative options, and internal helpers that leaked into the surface.

Done when every exported piece from step 2 is accounted for and every unexercised or test-only item is flagged.

## 5. Reflect

Step back now that the full surface, its call sites, and its export accounting sit in front of you. Critique the design candidly against the `coding` skill, the project's glossary and ADRs, and the idioms of the language and framework across these angles:

- Composition and ergonomics. Call-site boilerplate, awkward wiring, integration cliffs where a small requirement change forces a caller to drop down a layer, or callbacks and indirection where direct calls and return values fit better.
- Surface economy and test leaks. Anything flagged in step 4, overly wide exports, overlapping ways to do the same thing, or config and parameters shaped for tests rather than production callers.
- Error model and invalid states. Inconsistent failure channels, unclear recovery paths, or misuse from step 3 that types, unions, or constructors could make impossible at compile time.
- Names and idioms. Terms that drift from the project glossary or the field's standard vocabulary, awkward variable or option names, or shapes that fight the language or framework.

Say plainly what looks clean and what looks wrong. For every real issue, point to the exact part of the surface or call site that exposes it and show a concrete replacement shape. Say when the surface holds up cleanly rather than inventing churn.

End with any open trade-offs that need my call, then stop and wait for my reaction before changing any files.

Done when every angle has been checked against the rendered surface and call sites, every flagged issue carries a concrete replacement shape or trade-off, and no files have changed.
