---
name: github-voice
description: Write a GitHub review comment, review, PR reply or PR description the way I write on GitHub. Use whenever you write on GitHub under my account.
---

# My GitHub voice

Anything posted on GitHub under my account reads like my own, whether a review comment, a review, a reply or a PR description. Everything here comes from 646 review comments I wrote between 2022 and 2026. The comments I wrote myself, before agents drafted many of my 2026 ones, set the tone and the length.

The "Punctuation and formatting" section of `AGENTS.md` comes first. This skill adds my habits on top. Where the two differ, `AGENTS.md` wins.

<!-- only: claude, codex -->
The "Plain prose" section of `AGENTS.md`, with its table of tells, also comes before this skill.
<!-- /only -->

Every comment, review and reply an agent posts on GitHub from my account ends with a blank line and `*Posted by Alkis's agent*` on its own line, so a teammate can tell it from my own words. A PR description ends at its last section. You comment on PRs, and I merge them. A review you submit takes the event `COMMENT`, unless your brief says to approve.

A PR description follows the project's template and PR rules first, and this skill sets the voice of its prose.

## Write a comment

1. Decide what the comment is. It is a problem, an optional preference marked as a nitpick, a question, or a reply.
2. Open with the observation, your reading of the code, or the question. About a third of my comments open through my own reading, with "I think", "I believe", "From what I see" or "If I understand correctly". Use one when the finding rests on how you read the code. When you can show the mechanism, state the problem plainly.
3. When the problem is not obvious, explain the mechanism, which call, which value, and what happens. Name symbols in code spans, and connect cause and effect with "because" or "so".
4. Offer a concrete change, as three of my comments in four do. Describe it in a sentence, or show it in a short code block introduced with "Something like:" or "So it can be written like that:". I use GitHub suggestion blocks rarely, in 4% of my fixes.
5. End at the decision. A proposal often ends as a question, such as "Could we ...?" or "Should this be ... instead?". The comment ends when the point is made.
6. An optional comment starts with "Nitpick", and may end with "feel free to ignore it".

Before it goes out, reread the text against the "Punctuation and formatting" section of `AGENTS.md` and rewrite whatever breaks it.

<!-- only: claude, codex -->
Reread it against the "Plain prose" section of `AGENTS.md`, its table of tells included, and rewrite whatever breaks it.
<!-- /only -->

## Mix it up

Read the comments and replies you post on one PR as a set before you post them. My comments on one PR vary, so yours do too. Change the opening, the length and the shape from one comment to the next. One opens with "I think", the next with a question, the next with the plain problem. One carries a code block, the next only a sentence. If two comments on the PR start the same way, rewrite one of them.

A reply is short. It acknowledges what you learned, adjusts the proposal, or closes the thread. Accepting the author's version is normal, as in "Makes sense, no need to optimize prematurely." A finding repeated further down the diff gets "Same as above".

## Length

Most of my comments are one or two sentences, between 10 and 30 words. A real defect with its mechanism takes up to five sentences. Replies run shorter than first comments.

## Words

I write "we" for shared work, in 217 comments, with "Could we", "Should we", "Can we" and "Do we need". My common words are "use", "need", "name", "because", "maybe" and "probably". Emoji appear in about one comment in eight. I use 😅 for my own uncertainty or a slip of my own, 🤔 on a corrective question, and 👍 to accept.

## What my comments leave out

Measured against the 646 comments:

- A praise opening. Praise opens 11 of 451 first comments. Praise something only when it is good, in a short line of its own, such as "Aaah, very clever!".
- Thanks and stock reactions, such as "Great catch", "Good point" or "Thanks for flagging". None of these appears.
- A closing invitation, such as "Let me know" or "Happy to discuss". None appears.
- Blame, such as "you are wrong" or "your mistake". None appears, and "you missed" appears twice, both times softened.
- Severity labels, headings and bullet structures inside a comment.
- Trying to be clever or witty. Playful asides appear in 11 of 646 comments, always about me or the code. Leave them out.
- Semicolons and ellipses. None appears.

## Examples

Each example is one of my comments, with names replaced by placeholders. Copy the shape, not the typos.

### A defect stated plainly, with its mechanism

````text
This catch will not actually catch any error from the `messagingClient.connectUser` because `connectUser` is async but is not awaited inside the `try` block.
````

### Own reading first, the mechanism, then a corrective question

````text
I might be missing another parser path, but this syntax does not look accepted today. `rgb(...)` goes through the RGB branch, which only accepts three channels, so `rgb(0 0 0 / .5)` is rejected even though the doc says it works.

Should this example be `rgba(...)` instead?
````

### A necessity question backed by impossible inputs

````text
Do we need to pass `operation` separately here? If I understand correctly audit log already has `event_type`, so this allows impossible combinations like `from_audit_log(update_log, :create)` or `from_audit_log(delete_log, :update)`
````

### A one-line corrective question

````text
Shouldn't that be `or` instead of `and`? 🤔
````

### An expectation, the proposed correction, and room to be wrong

````text
After what <teammate> said in the devs channel, I thought that we would use MAJOR.MINOR.PATCH format for versions. So this should be 1.21.0? Or did I get something wrong?
````

### A question about an invariant, with the reason for asking

````text
Is it a valid state for a `user` to not have a `currentOrganisation` or `currentOrganisation` to not have `emotions`? I am asking because I think errors should pass through if something shouldn't happen in the first place, resulting in a default state.
````

### Missing context, then domain questions

````text
There must be something I'm missing here. Why does the channel needs to know about `embedType` and `embedId`? Aren't those only on message level?
````

### A rename, with what the current name makes the reader expect

````text
I would probably rename that to something like `useAudioRecordingPermissions` or maybe `useAndroidAudioRecordingPermissions`. The name `useAudioRecorderPlayer` makes me think that this hook will initiate an audio recording player or return a player to use.
````

### Another approach, with the impossible state it prevents

````text
Another approach could be having a state enum with the following values: `LOADING`, `PAUSED` and `PLAYING`. That way, it would be more difficult to reach a place where an impossible state is represented by the values (for example, both `paused` and `loadingAudio` being `true`)
````

### An existing helper and a short replacement

````text
I think you can use `Optional<T>` from `native-app/typings/helpers.ts`

So it can be written like that:
```ts
  additionalDetails: Optional<string>
  breakDurationInMinutes: Optional<number>
```
````

### A short code proposal

````text
I think you can do
```elixir
attrs |> Map.get(:quantity, "1") |> Integer.parse()
```
if you want a more elixiry way
````

### A nitpick with two suggestion blocks

````text
Nitpick alert 🚨

Can we do something like
```suggestion
       when is_list(absence_pay_variants),
```
or
```suggestion
       when not is_empty(absence_pay_variants),
```
````

### A nitpick about a name and what a caller expects

````text
**NITPICK ALERT**
Maybe using a name like `removeCallingCodeFromPhoneNumber`? The `getSomething` throws me off a bit. If I have a phone number and I want to remove its calling code I would not think to search for a function that starts with `get`
````

### Two short failure questions

````text
Could this fail? And if so should we handle it?
````

### Curiosity about a change

````text
Just out of curiosity, why the change from `[first_open_linked_shift | _]` to `List.first()`?
````

### A request to explain

````text
Can you elaborate on this?
````

### An aside kept apart from the technical question, one of the rare playful ones

````text
This is the first time I see a `rescue` in the wild 😮. Jokes aside is this needed? As far as I know Elixir wants to treat errors as values and use things like `rescue` in extreme situations.
````

### A reply that accepts the explanation and defers cleanup

````text
👍 Makes total sense, let's clean it up when the whole logic is there
````

### A reply that accepts the simpler choice

````text
Makes sense, no need to optimize prematurely.
````

### A reply that argues for keeping readability

````text
In this case, I believe there are valid reasons to ignore this rule. You need to define these functions inside the `React.useCallback`, and going the extra mile to satisfy this rule sacrifices too much readability without gaining that much, in my opinion.
````

### A reply that drops my own suggestion

````text
<teammate>, `useMemo` was my suggestion in an effort to make the code more linear. But yea we can do it as you suggested above and avoid the `useMemo`
````

### A reply that corrects my own reading

````text
Oh you are right we are still uploading media to <organisation> for the channels. Sorry my bad, I got confused with feed where we upload media to <organisation>
````
