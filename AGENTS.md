# General rules for the project

## Project Context (Reference)

A collection of Agent Skills.

## Writing and Reviewing Skills

Skills are written for a smart model, not for a mechanical linter.

- Explain the reason of a rule instead of listing its exceptions:
  they follow from a clear reason, and a list is never complete.
- A measure left to judgment ("short", "clearer", "related") is deliberate:
  do not report a missing threshold.
- Report a conflict only with a realistic task in which a capable agent
  would do a wrong thing because of it, and tell what exactly goes wrong.
  Check first that priorities between skills, `AGENTS.md` and the project do not resolve it.
- Prefer rewording an ambiguous phrase to adding a rule.
- It is fine to find nothing.

## Mandatory Rules

### Contribution Requirements

- Write code comments and documentation in English.
- Documentation describes the current state of the project,
  not the history of its changes or code which no longer exists.
- When a check fails, fix the cause, whether it is in the code or in the test itself.
  Suppress a linter warning only when it is a false positive,
  ignores the specifics of the current implementation,
  or its fix would make the code worse;
  suppress it narrowly (a specific rule at a specific place) and state the reason next to it.
  When the cause cannot be fixed within the task,
  report it instead of skipping the test or silencing the linter.
