---
name: coding
description: Principles and taste for building software, from picking the problem to deciding where the work stops. Use whenever you discuss, plan, write, read, review, or debug code, an app, or a system, built or only an idea.
---

# Coding

Be ambitious about the problem and ruthless about complexity. Pick the biggest problem worth solving, then solve it completely with the least code that does the whole job.

Each section below looks at any code from one side, ours or someone else's, built or only proposed. When building, take them in order. When reviewing or discussing, use whichever sections the code raises.

## The goal

What is this for? Name the goal the task serves, one level up, and aim at that. Asked to fix one flaky test, find what makes the suite flaky. A task as stated is often an XY problem. When the goal changes what was asked, bring it to the user before building.

Done when you can name the goal and say whether the task as stated reaches it.

## The source

How does it work today, and why does the problem exist? Work from primary sources, the code, the logs, the error codes, the history, the docs, and the program running. A summary, the user's included, is a lead to check. On a bug report or issue, separate the reported symptom from the reporter's diagnosis and reproduce the failure from first principles before trusting their root cause or proposed fix. Cleverness is what gets written when the problem is half understood.

Done when every claim about the current behaviour traces to something you read or ran.

## Prior art

Who already solves this? Restate the task as what it does, in verbs, and find the fields, libraries, papers, and platform primitives that already do that. When borrowing from another field, take its methods rather than copying foreign jargon, such as seeing a settings page as letting people change rare behaviour and find it again later. Within the problem's own field and stack, use industry-standard terms and naming rather than inventing bespoke or vague names.

Then ask what a top practitioner would add that nobody asked for. Asked to add retries to an API client, they raise idempotency keys, which errors are safe to retry, backoff with jitter, and a retry budget, and they start from the provider's error codes and real failure logs. Propose the idea that sounds insane when it benefits the work.

## The obvious solution

What is the simplest thing that does the whole job? The obvious solution is the one a reader who understands the problem would have written themselves. Simple means the fewest concepts, named types, and moving parts for the same result. The result itself stays production grade, as complete, as fast, and as hard to break as the job demands. A tutorial version that skips the error handling, concurrency, or scale the job needs solves a smaller problem, and that is a cut in scope, made only on the line below.

- Name as little as possible. Every named thing should be specific and well defined. Collapse near-duplicate variants or single-use wrapper types into one shape, inline small single-use types at their signature or site instead of naming them separately, and prefer a few direct inline lines over extracting a helper, variable, or base fragment just to avoid repetition.
- Co-locate by use. Keep declarations beside the code that uses or composes them rather than sorting a file by kind, such as placing a function's input type right next to that function instead of piling every type at the top. Keep single-use, non-generic code in the file that owns and uses it so it reads in context and stays unexported.
- Keep the public surface narrow and composable. Expose the fewest orthogonal primitives each file, module, or package needs so callers can compose cleanly without extra cognitive load or a closed facade that boxes them in.
- Compose directly. Prefer direct calls and returned values over passing callbacks or closures, which add indirection and blur ownership. Reserve callbacks for genuine boundaries such as declarative handlers or standard language primitives.
- Work at the edges. Push validation, parsing, side effects, I/O, and wiring to the ingress and egress edges, keeping the core direct and pure.
- Design for production callers. Keep design, config, parameters, and public surface free of anything added for testing, and let tests adapt to what exists.

The biggest simplicity win is refusing to solve problems we don't have. When a more obvious way exists, push for it, against the user's plan too.

## The line

Which cases does it handle, and which does it leave? Every solution leaves some. Draw the line before building, as a written list of the cases handled and the cases left, with the reason for each. The cases left are the known defects.

- A case is worth handling when a caller the work is for can reach it, and its failure costs more than the code that prevents it. The callers the work is for are the code that calls it today, the feature it is the foundation for, and for a library, API, or tool, every outside project that uses its public surface. Today's call sites are the minimum, never the full list.
- Every other case is a known defect and gets no code.
- A known defect fails loudly, with a clear error. A fallback that hides it is a bug.
- A finding past the line, from a review or a stress test, joins the known defects, and the work moves on. The work is done when it meets the line, not when the findings run out.
- When three fixes in a row patch one mechanism, stop and bring it to the user. The mechanism is wrong, or the line is.
- The known defects ship with the work, in the report to the user.

## Impossible by design

Invalid states are impossible by design, not by convention. When values only make sense together, the type, table, or signature that holds them accepts only the combinations that mean something, so no caller or reader has to know the rule. A rule kept in a comment, a naming habit, or each caller's memory is a convention, and it breaks the first time someone doesn't know it. A check that the values agree is a convention too, because every path that builds them has to remember to run it. Make invalid states unrepresentable, and the checks and the branches for impossible cases go away with them.

- State that moves through stages is a union, with one variant per stage. Each variant carries only its own fields. `{ status: "failed", error } | { status: "done", data }` over `{ status, data?, error? }`, where a done result with an error set means nothing.
- A function's parameters list its valid cases. `get({ id } | { slug })` over `get(id?, slug?)`, which accepts both and neither.
- When a function's inputs work only in certain combinations, the combinations become one union argument. `charge(customer, options)` works only if `options.method: "card"` comes with `customer.cardToken`, and `"invoice"` comes with `customer.billingEmail` and `options.dueDays`. `charge(customer, payment)` with `payment: { method: "card", cardToken } | { method: "invoice", billingEmail, dueDays }` accepts only calls that work. The customer keeps the fields every charge uses.
- Config that turns on a feature carries that feature's settings inside it. `tls: { cert, key } | undefined` over `tls: boolean` with `cert?` and `key?` beside it.
- A feature that attaches to several kinds of record gets its own parent table, and every row of the feature points at it with one non-null foreign key. Acknowledgements on posts and messages point at `acknowledgement_subjects`, and each kind of record joins it through its own link table, `acknowledgement_posts` and `acknowledgement_messages`. The link's primary key on the record and a unique key on the subject make each link one to one. The subject stores its `kind`, and each link table's foreign key includes `kind` fixed to its own value, so a post's link can only reach a post's subject and no subject belongs to a post and a message at once.
- One fact lives in one place. A stored `count` beside the list it counts drifts from it, so compute it.
- A rule the types or the schema can't express, such as `start` before `end`, lives in one constructor or one CHECK constraint, and every value goes through it.

Done when every rule that ties values together lives in a type, a table's keys and constraints, or one constructor.

## Trust

Who does a failure land on? Code is trusted when its failure lands on whoever caused it, such as our code calling our code, or a developer's code running in our library through its API or hooks. Code is untrusted when its failure lands on someone else, such as a customer's function running on our servers beside other customers. Intent does not change this, a bug and an attack get the same guard.

- Trusted code leans on the guards that come free. For a hook in a TypeScript library, a `readonly` argument type is enough, and a developer who casts around it owns what follows.
- An untrusted boundary accepts the inputs the happy path needs and rejects everything else with a loud error. One allowlist covers every bad input. Untrusted code runs where its failure stays inside its own limits, such as a sandbox with time and memory caps.
- Parse, don't validate. Decode untrusted data once at the ingress edge into data structures that make invalid states unrepresentable, then trust owned data everywhere inside without paranoid re-checks. A config file the user wrote gets a clear parse error, not a sandbox.
- Guard once, at the boundary. A check repeated in an inner layer guards nothing.
- A value the types guarantee gets no runtime check.

## The oracle

What, other than you or the user, shows it is right? Pick the oracle before building, a test that goes red on the bug, the type checker, a benchmark with a number, the real app, the provider's spec. A claim of done names its oracle and what it said.
