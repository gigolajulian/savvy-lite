# savvy-lite

`/savvy-lite <task>`: the session model plans and reviews, cheap workers build. Haiku does the mechanical work, Sonnet does normal and careful work, Opus is a reserve for one hard task at most. Made for the Pro plan.

A low-cost fork of savvy-flow from [johnnyvizz/claude-kit](https://github.com/johnnyvizz/claude-kit) (MIT, see LICENSE). Same flow, cheaper workers, plus budget rules (small tasks skip the flow, fewer and larger worker tasks, no pasted file contents in briefs).

## Install

```
claude plugin marketplace add gigolajulian/savvy-lite
claude plugin install savvy-lite@savvy-lite
```

Start a new session, set it to Sonnet, then run `/savvy-lite <task>`.

| Worker | Model | For |
|---|---|---|
| lite-haiku | Haiku | edits, config, searches, running tests |
| lite-sonnet | Sonnet, medium | normal features, known bugs |
| lite-sonnet-careful | Sonnet, high | messy code, refactors, edge cases |
| lite-opus | Opus, high | reserve, one per run |
