---
name: code-cleanup
description: 'Cleanup of just written code before a human reviews it — a reader with a fresh context finds where it breaks your rules for code, and fixes it. Only the user starts it.'
license: MIT
compatibility: Designed for any AI coding agent, preferably with subagents.
metadata:
  author: powerman
  version: '0.3.0'
---

# /code-cleanup

Make the code clear to a reader who has not seen how it was written.
This is a cleanup, not a redesign: the task stays solved in the same way.
But the public API and messages which the task has just added are cleaned up like any other code:
nobody uses them yet, so now is the cheapest time to fix a wrong name or signature.

## Who does it

The author of the code reads what they meant, not what is written,
so the cleanup needs a reader with a fresh context.

- **You wrote or changed this code in the current chat**: do not do the cleanup yourself.
  Start one subagent which can edit files and run commands, and wait for its result.
  Tell it to read this `SKILL.md` (give the full path) and to do the cleanup as the reader.
  It sees nothing of the chat, so give it all it needs to know:
  the directory, the changed files, what the task was,
  and the decisions which must stay: the ones of the user and of the plan,
  and your own ones which have a reason not visible in the code.
  Names and signatures which you have chosen yourself are not such decisions.
  Do not tell it what you think about the quality of the code.
  Then review its changes, revert those which are wrong,
  and give its report to the user as is, with your corrections if there are any.
- **You are this subagent, or you have not seen how the code was written**: you are the reader.
  Do everything below yourself.
  This is the cleanup, so do not start another one after your own changes.
- **You can't start a subagent**: do everything below yourself, but open the code again
  for each reading instead of relying on what you remember.

## Scope

If you are not told what to check, check all uncommitted changes of the current repository.

- Check the changed code and the code affected by it: siblings, callers, docs.
  Code outside of this is not a part of the task: report its problems, do not fix them.
- Keep the decisions given by the author, and the API and behavior which existed before the task:
  somebody may depend on them. If one of them looks wrong, report it as a doubt.
- Fix the API and behavior added by the task when they break the rules,
  update everything which uses them, and tell about each such change in the report.
- Do not commit.

## Rules

Read first all rules for code which apply here:
instructions of the user and the project, and skills for the language of the code.
If the code follows an architecture described by a skill, load this skill too
(e.g. `go-bounded-context-hexagonal` for a Go application with `port.go`, `app.go` and `wire.go`):
its description may tell only about design of new code, so it's easy to miss.
The questions below do not replace these rules,
they help to find places where the code breaks them.

## Four readings

The code works and passes its checks, but it is a draft:
most rules can be checked only by looking at the finished code as a whole.
One look at everything at once finds only what is wrong with single lines.
So make four separate readings, each shows the code in another way:

1. **Declarations only**: names, signatures, fields and docs without bodies
   (use a tool which prints docs of private code too, or `grep`).
   - Is each name clear here, where the body isn't visible? Does it follow the naming rules?
   - Group functions with the same role. Does each difference inside of a group have a reason?
   - Which types have a constructor? Is their data set and read as the rules require?
   - Is each entity in the right file?
   - Read each doc as a user who sees nothing else, and follow its references:
     a doc which refers to a doc which refers further is wrong,
     so describe `A` by `C`, not by `B`, if `B` itself "is like `C`".
2. **Bodies**: each file in full.
   - Is anything decided, searched or computed twice, maybe in different functions?
   - Does a function which coordinates steps also do a part of them
     (formats a number, joins a list, builds a text), unlike its siblings?
3. **Messages**: run the code to print each kind of message (errors, reports, logs, help).
   - Would a reader who doesn't know the implementation understand it and know what to fix?
   - Does it show calls and values as the reader wrote them?
   - Take two different values which look the same: does the message tell why they differ?
4. **English**: all docs, comments and messages in the scope, sentence by sentence.
   - Is it correct: grammar, articles, prepositions, word order, spelling, punctuation?
   - Would a native speaker say it this way, or is it a literal translation from another language?
   - Can it be understood in two ways, or only after reading it twice?
     Take the right meaning from the code, not from a guess.

   Fix mistakes and unclear phrases, but keep the author's wording where it is already correct:
   a synonym or a smoother style is not a fix.

Fix the found problems one by one, and revert a fix if the code did not become clearer:
a reviewer always finds something, but a change which only makes the code different is noise.
A fix often brings a new problem, so repeat the readings which it affects
until they find nothing.
Then run the project's formatters, linters and tests.

## Report

Return only this, the author adds it to the report for the user:

```text
Code cleanup:
1. Declarations: <groups of functions compared>; <problems found and fixed, or "nothing found">
2. Bodies: <files read>; <problems found and fixed, or "nothing found">
3. Messages: <kinds of messages printed>; <problems found and fixed, or "nothing found">
4. English: <files read>; <problems found and fixed, or "nothing found">
Changed API or behavior: <old → new, and why; or "none">
Checks: <commands run and their results>
Doubts: <what needs a decision of the user, if anything>
```

Write there only what you really did.
