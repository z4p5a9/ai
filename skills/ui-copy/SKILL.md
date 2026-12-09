---
name: ui-copy
description: UI copy conventions for user-facing interface text. Use whenever you write, edit, or review controls, links, and labels, input placeholders and helper text, or system feedback such as errors, confirmations, empty states, and toasts.
---

# UI copy

Interface copy is signposting and chrome, not conversation. Write in a calm, neutral, utilitarian register like native macOS apps, Linear, and Stripe. The interface is a tool, not a person, so every string helps the user scan, decide, or recover with the fewest words that stay clear.

Match the product's existing casing, vocabulary, and tone first where the codebase already sets a pattern. UI copy follows its own punctuation and phrasing rules rather than the prose sections of `AGENTS.md`.

State actions and facts directly in the user's domain rather than system internals, "Notifications" over "Webhook config" and "Payment pending" over internal enum names. Leave out first-person voice like "I" and "we", apologies like "Sorry" and "Oops", motivational filler like "Awesome!" or "You're all set!", and exclamation marks in routine states.

## Layout, economy, and accessibility

- Write for the container where the copy renders, such as narrow columns, sidebar items, table cells, or command palettes. Keep strings short enough to survive 200% browser zoom, Dynamic Type scaling, and 30% to 50% translation expansion without clipping or awkward wrapping.
- Prefer shorter copy and natural wrapping over ellipsis truncation. Never hide essential information behind `...` or hover-only tooltips that keyboard and touch users cannot reach.
- Cut every word that adds no clarity, including filler phrases, unnecessary articles, and nouns the surrounding heading or container already supplies. When a single unambiguous word does the job, use one word over two.
- Front-load the distinguishing word so strings stay legible when scanned or truncated, "Export CSV" over "Click here to export as CSV".
- Give each string one job. When helper text, a tooltip, or an error grows past two short sentences, move the extra detail to a linked doc or expandable disclosure instead of cramming prose into chrome.
- Write interactive labels so they make sense read out of context in a screen reader's buttons or links list. Give every icon-only control an explicit accessible label, and keep visible form labels outside inputs rather than replacing them with placeholders.

## Elements

### Buttons and actions

Lead with a specific verb in sentence case, with no trailing period. When surrounding context already makes the target unmistakable, use a single unambiguous verb like "Save", "Edit", "Copy", "Cancel", or "Send". Add the object when multiple targets exist or on destructive confirmations, like "Delete project" or "Export CSV". Match the verb in the preceding heading or dialog question rather than generic "OK", "Yes", or "Submit".

### Links

Name the destination directly, like "Billing settings" or "Privacy policy", so the link makes sense in isolation. Use buttons for in-page actions and links for navigation, never vague text like "Click here", "Read more", or "Learn more".

### Labels, headings, tabs, and toggles

Use short noun phrases in sentence case, such as "Display name" or "Email notifications", with no trailing colon or period. Phrase toggles and checkboxes for the enabled state, such as "Auto-save drafts", rather than negated options that force double negatives.

### Placeholders

Show an example value or expected format, such as "name@company.com" or "Search projects", with no trailing period. Placeholders vanish when typing begins, so put required rules in helper text and never repeat the field label inside the input.

### Helper text and tooltips

Add one short declarative sentence stating a constraint, format, or consequence that the label cannot carry, such as "Up to 64 characters. Shown on invoices." Omit helper text whenever the label is already self-evident.

### Validation and error messages

State what failed and how to recover in one or two short sentences, such as "Password must be at least 8 characters." or "Could not save changes. Check your connection and try again." State the condition neutrally without blaming the user, apologizing, or exposing raw stack traces or internal codes unless the user is a developer who acts on them.

### Confirmation dialogs

Ask the concrete action in the title, such as "Delete API key?". State the irreversible consequence in one sentence, such as "Requests using this key will fail immediately." Repeat the exact verb and object on the destructive button, "Delete key", paired with "Cancel".

### Empty states

State what is absent neutrally, such as "No webhooks". Add at most one short sentence explaining what appears here once created, and offer one primary action button, such as "Add webhook".

### Toasts and status text

Report state changes in one to three words using the same verb as the action that triggered them, such as "Published" after "Publish", "Copied", or "Saving". Omit trailing periods on single-line status text.

## Consistency and punctuation

- One concept keeps one word across every control, dialog, and status message in a flow. Keep distinct actions separate, such as "Remove" for unlinking from a list and "Delete" for permanent destruction.
- Default to sentence case everywhere unless the project uses another convention.
- Omit trailing periods on fragments, labels, buttons, links, placeholders, headings, and single-line tooltips or toasts. Use periods on multi-sentence helper text, dialog bodies, and error messages.
- Use straight quotes. Compact parenthetical units or qualifiers are fine in UI labels when they aid scanning.

## Check before finishing

Audit every user-facing string you added or edited before finishing.

- Register and economy. Neutral, utilitarian, and in the user's domain, cut to the fewest clear words with no conversational filler, apologies, or first-person voice.
- Layout and accessibility. Fits its container under 200% zoom, scaling, and translation expansion without relying on truncation, and every button, link, and icon control reads clearly out of context.
- Element fit and consistency. Every element follows its rule above, and casing, punctuation, and action verbs match the surrounding product across the whole flow.

Done when every added or edited UI string passes all three checks.
