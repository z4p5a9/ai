---
name: challenge
description: Challenge a design, code, UI, or idea across Neon, Fable, and Astra and synthesize the right path.
disable-model-invocation: true
---

# Challenge

A challenge sends whatever we are looking at, whether code, UI, a plan, or an idea, to Neon, Fable, and Astra at once, tests it from four angles, and synthesizes what survives into the clearest path forward. Leave every file as you found it until I choose a path.

## 1. Frame

Gather what a fresh agent with no thread history needs to inspect the subject on its own:

- the subject as it stands, with paths to files, diffs, docs, or screens when they exist, or the full proposal written out when it lives only in conversation
- the goal the subject serves
- the real constraints that bind it

Form your own position on what to keep or change and why. Keep it separate from the neutral brief. Leave out why we prefer the current shape so subagents do not anchor on it.

Ask me only when something essential is missing or ambiguous.

Done when you have an initial position and the neutral brief holds everything a fresh agent needs to inspect the subject without this thread.

## 2. Fan out

Start three fresh read-only subagents in parallel, one each on Neon, Fable, and Astra, even when you run on one of those models. Give every subagent the neutral brief from step 1 and ask it to cover all four angles with concrete examples, names, or replacement shapes for each:

- Devil's advocate. Question the premise, surface hidden assumptions, and trace concrete scenarios where the current shape breaks or fails under real use. Write this part around assumptions and failure modes, because framing a challenge as an attack can trip OpenAI's prompt filter on Astra.
- Industry standards. Restate what the thing does in plain verbs, compare it against how experts and mature systems solve the same problem, and name the standard patterns, conventions, or capabilities this version misses or reinvents.
- Field terminology. Map each concept, role, and operation to the standard names an experienced practitioner from outside the project would expect on sight. Flag any current name that misleads or collides with a standard term in the field and give the standard replacement.
- Reframe and simplify. Step back from the current structure and propose a different model, boundary, or representation that makes the thing smaller, simpler, and harder to break. Eliminate invalid states and impossible flows by design instead of convention, and spell out the concrete replacement shape.

Done when all three models have reported on all four angles.

## 3. Verify and synthesize

Compare the three responses with your initial position. Check factual claims about the code, APIs, specs, or constraints against primary sources, and drop misreads and generic advice that breaks a real constraint.

Cluster what survives by idea rather than by model, and tag each point with the models that raised it. Keep a strong insight from one model alongside points where models converged, because catching another model's blind spot is why we run all three.

Connect findings across the four angles to find the underlying structural moves. Where a terminology fix, a standard pattern, and a simplification point at the same root change, fold them into one coherent path. Weigh trade-offs where valid suggestions pull against each other, and commit to the path you think is best.

Done when every kept claim is verified against primary sources, every dropped claim has a reason, and the surviving points resolve into a recommended path or concrete avenues.

## 4. Present

Write the synthesis so every point stands on its own without context from the subagent threads:

- Open with your recommended path and why, or the distinct avenues when a genuine trade-off needs my call, with your pick first.
- Lay out the verified findings that back it, grouped by theme or angle, with model tags on each point so convergence and lone catches stay visible. Use a compact table for terminology changes when renames are proposed.
- Name any open trade-offs where good options pull against each other, framed as concrete calls for me.
- Note any recurring subagent claim you dropped after verification so I know it was checked.

Stop here and wait for my decision before changing anything.

Done when the recommended path, its backing evidence with model attribution, and any calls for me are shown, and no files have changed.
