---
name: commenting
description: Deciding whether a comment earns its place and writing it, in any language. Use when writing or editing a comment, doc block, or module header, changing code that carries one, or defining a new module or exported API.
---

# Commenting

Code reads bare by default. Most files, functions, types, and properties need zero comments because their names, types, signatures, and structure carry their meaning.

Comments live in two places only, a doc block on an exported symbol and, rarely, a module header. Exported means visible outside the module that declares it. Code inside function bodies, private declarations, and internal helpers stays bare. When code seems to need an inline comment to explain what it does or justify how it works, rewrite the code with clearer names, stronger types, an assertion, or a small helper until it reads bare. When you change code that already carries such a comment, the rewrite removes it.

The project's own comment rules win where they differ from this skill, such as a repo that allows a one-line comment on an external quirk. Read such an allowance narrowly. First rewrite the code so it carries the fact, and keep the comment only when no rewrite can.

Every comment you keep must pass the **deletion test**. Ask what a reader loses if you delete it. When the file name, symbol name, signature, type, or surrounding code already says the same thing, delete the comment. Never move a forbidden inline or internal explanation into a module header or an exported doc block.

## What earns a comment

A comment earns its place only by carrying a concrete fact the code cannot express:

- An invariant or contract the type system does not enforce, such as a unit, bound, sort order, idempotency guarantee, fail-safe default, thread or transaction boundary, or what happens when an optional argument is left out.
- A choice between alternatives, opening with "Use when", "Use to", or "Use over".
- A gotcha or failure condition, with the trap stated flat and the way out. "The handler must not throw. A thrown value becomes a crash, not an error. Use try when throwing is expected."
- An external constraint that shapes the contract, such as a wire format, platform behavior, or third-party quirk.

## Doc block

A reader sees a doc block at the call site without opening the file, so it stands alone there. The signature carries the parameters, the return value, and the error types, and the prose leaves them to it.

Inside a project, where exported only means visible to another file or target in the same repo, symbols stay bare by default. Write a doc block only when the symbol carries a fact from the list above that its name and signature hide. Open with that fact, or with one concise sentence followed by the fact below. Never add a doc block only because a symbol is exported.

On a published library surface that external projects import without reading the source, public entry points carry a short reference summary plus any contracts, alternatives, gotchas, or examples below. Even there, leave self-evident getters, trivial initializers, and obvious enum cases bare unless they carry a unit, bound, default, or invariant.

When a doc block opens with a summary sentence, a function opens with a verb such as "Creates", "Returns", or "Checks", and a type names what it represents at the level of the whole rather than listing its fields. Put each extra kind of fact in its own paragraph or list below, using prose for one fact and a list for two or more. Whether sections carry headings follows the project's doc tool.

```
Returns the user's display name, falling back to the email when no name is set.

Use over formatName when the value is shown to the user. formatName returns an empty
string for a missing name, this never does.
```

```
Represents the time range between two instants, where start is always before end.
```

A property or enum case gets a doc block only when its name and type hide a unit, bound, default, omission rule, or relation to another field.

```
Configuration for an outbound request.
  timeout: Duration       Total budget, including connection setup and retries.
  correlationId: String   Forwarded unchanged to downstream services.
```

An example belongs only on a symbol that another project imports, when the call shape or outcome is not obvious from the signature. Code inside the project reads its own call sites and needs none. Write around ten lines with one insight, exactly as the consumer writes it, using the package's public entry points and showing the outcome beside the call. Delete an example that only restates the prose.

```
import { parseDuration } from "@acme/time"

parseDuration("1h30m")  // => Duration(minutes: 90)
parseDuration("90")     // => fails with MissingUnit
```

## Module header

Most files get no module header. Skip it on single-type files, views, screens, table definitions, thin wrappers, and any file whose name and primary declaration already state its job. Never repeat a file's primary exported type comment at the top of the file.

Write a module header only on a multi-symbol module entry point or a subsystem file whose overarching mental model or boundary contract cannot be seen from any single symbol inside it, and only when the language and project support file headers.

Keep it to one to three sentences at the start of the file, with an empty line before the imports, stating the boundary contract or mental model. Never list the file's exports, fields, or cases as a directory, never narrate private helpers or internal control flow, and never copy constants or fixture names that live in the code.

```
Parses raw CLI arguments without applying defaults or reading the environment.

Every option stays explicit on the parsed command, and unknown flags fail at parse time
so callers never branch on partial configuration.
```

## Voice

Write comments as impersonal API reference documentation, in the register of Go doc or Rust standard library docs. Present tense, third person, declarative, and technical. State facts rather than addressing or coaching the reader.

Follow the "Punctuation and formatting" section of `AGENTS.md`, and wrap each comment at the line width the project's formatter uses, or at 100 characters when the project sets none.

A comment is complete on its own. Call things by the names a reader would search for and carry the reason inside the comment, without pointing at another comment or an external document.

## Audit before finishing

Read every comment you wrote or touched, plus the existing comments on symbols you edited and the module header of any file you modified, as a developer on their first day with only the code in front of you:

- Deletion test. Remove any comment whose information already lives in the file name, symbol name, signature, type, or code.
- Suspect one-liners. Check every one-line comment closely. Most one-liners only paraphrase a name, signature, or file contents, and the fix is to delete them rather than pad them. Keep a one-liner only when that single sentence carries a concrete hidden fact such as a unit, bound, ordering, invariant, or fail-safe default.
- No directories or walkthroughs. Delete any module header that lists what the file contains, echoes its primary type, or walks through internal implementation details.
- Existing comments in scope. Update or trim any existing comment on edited symbols or modified file headers that drifted from the code, and delete any that fail the deletion test. Leave unrelated symbols alone on third-party repos or tightly scoped PRs.
- First-day clarity and voice. Every term reads plain or carries its own explanation, in present-tense, third-person reference register.

Done when every comment in your change, including existing comments on edited symbols and modified file headers, sits in an allowed place, passes the deletion test, and contains no signature echoes, file directories, or internal walkthroughs.
