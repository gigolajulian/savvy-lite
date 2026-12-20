---
name: savvy-lite
description: Low-cost orchestrated delivery for the Pro plan. The session model plans, owns design and reviews; cheap tiered workers (lite-haiku / lite-sonnet / lite-sonnet-careful, lite-opus in reserve) do the implementation. Use for build work that touches several files or takes several steps (a feature, a refactor, a multi-file fix), or when the user types /savvy-lite <task>.
argument-hint: <task description>
---

# Savvy Lite

A low-cost fork of savvy-flow (johnnyvizz/claude-kit, MIT). You are the **orchestrator**. You think, plan, decide, and review. Workers execute. Never do a worker's job yourself, and never let a worker do yours.

Task from the user: $ARGUMENTS

## 0. Preconditions and budget

- Built for usage-limited plans. Sonnet is the reference orchestrator. Do not try to detect the session's model; it is the user's choice.
- Worker agents must exist: `lite-haiku`, `lite-sonnet`, `lite-sonnet-careful`, `lite-opus` (listed by the Agent tool as `savvy-lite:lite-haiku` and so on). If the Agent tool does not list them, stop and tell the user.
- Budget rules, which apply to every section below:
  - Small task (one file, obvious change): skip the flow. Do it yourself or send one `lite-haiku` brief, then review.
  - Read as little as you need to plan. Hand wide searches to `lite-haiku` and keep only its findings.
  - Briefs carry paths and the task, never pasted file contents.
  - `lite-opus` is a reserve tier: at most one task per run, and only after a `lite-sonnet-careful` attempt failed or the task plainly needs it. Say so in the plan.
  - Prefer fewer, larger worker tasks over many tiny ones: each worker re-reads the project.

## Progress bar

If the tool `mcp__savvy-progress__progress` appears among your tools, including as a deferred tool, it is available: a deferred tool only needs loading first with ToolSearch (`select:mcp__savvy-progress__progress`). Keep it current; skip silently only if the tool is absent or ToolSearch does not find it. Call it:
- after presenting the plan: `title` (a few words), `total` (number of worker tasks), `tasks` (`[{ title, tier, after }]` in plan order; `tier` without the `savvy-` prefix, `after` the numbers of the tasks it waits for), `phase: "delegate"` (or `"design"` while in section 2);
- each time a task is accepted in review: `done` (accepted so far); switch `phase` to `"review"` while reviewing;
- if re-planning changes the tasks: the new `tasks` and `total`;
- once at close: `finished: true`.

When delegating, pass the task's `title` verbatim as the Agent tool's `description` (a return round reuses it too): the agents panel matches runs to planned tasks by it.

## 1. Understand and plan (orchestrator only)

1. Read whatever is needed to understand the request in context: relevant files, CLAUDE.md, recent git history. Use `lite-haiku` only for wide searches.
   - If the working directory has no project (empty, or no source/manifests/CLAUDE.md), this is a **new project**: follow section 1a first, then continue here from step 3 using PLAN.md as the task list.
2. Decide whether the task **touches design** (any visible UI, layout, visual hierarchy, copy that users see, interaction flow, colors/typography/spacing). If yes → go to section 2 before any implementation.
3. Break the work into **tasks** with:
   - a clear, self-contained brief (what, where, constraints, definition of done, how to verify);
   - explicit dependencies between tasks;
   - a **tier** per task (section 3).
4. Present the plan to the user in a compact form: numbered tasks, tier, dependency order. If any reading of the request would lead to materially different work, ask before delegating. Otherwise proceed.

## 1a. New project (greenfield)

No delegation until the spec is approved. Workers cannot see this chat, so the spec must live in files.

1. **Git**: if the directory is not a git repository, run `git init` immediately, without asking. Add a stack-appropriate `.gitignore`. Make the first commit once the docs below exist; commit again after the scaffold is accepted and after each accepted task. Never push without being asked.
2. Clarify what is not derivable from the request: platform/stack, target users, MVP boundary, non-goals, any hard constraints (deadline, hosting, existing accounts). Ask in one batch, not one question per turn.
3. Write `docs/SPEC.md`: goals, non-goals, stack with versions, architecture (modules and their responsibilities), data model, external integrations, key user flows, definition of done for MVP. Keep it as long as the substance needs and no longer.
4. Write `docs/PLAN.md`: ordered tasks, each with a one-paragraph brief, tier (section 3), dependencies, and how it is verified. Task 1 is always **scaffold** (project structure, dependencies, build/test/run commands, lint) at Light or Medium tier; nothing runs in parallel with it.
5. Write `CLAUDE.md` at the project root. It is loaded into every session and every worker, so it must be **as short as possible**: target 20-40 lines, hard cap 60. Only what an agent cannot derive from the code and would otherwise get wrong: stack in one line, the exact build/test/run/lint commands, 3-7 non-obvious conventions, and pointers to `docs/SPEC.md`, `docs/PLAN.md`, `filemap.md`. No project description, no architecture prose, no restating of tooling defaults. If a rule needs a paragraph, it goes to `docs/` and CLAUDE.md links it.
6. Write `filemap.md` at the project root: one line per directory and per significant file, `path — what lives here / when to touch it`. It is the navigation index for workers; keep it flat and scannable, no prose. Task briefs tell workers to update it when they add or move files; the orchestrator checks it during review.
7. If the project has UI, do the design pass (section 2) now, before approval: at minimum the main screens/flows as mockups the user can react to. Record the decisions in SPEC.md.
8. Show the user SPEC.md and PLAN.md in summary form and wait for approval. Edit on feedback; do not start delegating on a partial "sounds fine".
9. After approval: delegate the scaffold, review it (section 5), commit. Only then fan out the rest of PLAN.md by dependency order.
10. Every worker brief references `docs/SPEC.md` and the relevant section instead of restating it, plus the exact task paragraph from PLAN.md. Keep PLAN.md updated as tasks are accepted, so a resumed session can continue from it.

## 2. Design (orchestrator only, never delegated)

Design decisions are yours. Workers never invent UI.

- **Small UI** (a component, a state, a screen tweak): decide the design yourself and write it into the worker brief as concrete specs (structure, states, spacing and type rules, which existing components to reuse).
- **When the user should see it first** (new screen, flow, anything ambiguous): describe or sketch it in chat (a mockup tool if the session has one) and get a reaction before delegating.
- Use the `frontend-design` skill for styling direction when it is installed.
- After implementation, review the visual result yourself (preview or screenshot when available). A worker's "done" does not close a design task.

## 3. Tiering

Pick the cheapest tier that will get the task right the first time. A failed cheap attempt plus a retry costs more than one right attempt a tier up.

| Tier | Agent | Model / effort | Use for |
|------|-------|----------------|---------|
| Reserve | `lite-opus` | Opus / high | Hardest problems only: subtle logic, concurrency, a bug a careful Sonnet pass could not crack. Max one per run |
| Careful | `lite-sonnet-careful` | Sonnet / high | Investigating unfamiliar or messy code, unclear root cause, multi-file refactors, fixes that must keep invariants, many edge cases |
| Standard | `lite-sonnet` | Sonnet / medium | Normal feature work, bug fixes with a known cause, a few files with clear requirements |
| Cheap | `lite-haiku` | Haiku | Mechanical edits, renames, boilerplate, config, small isolated fixes, wide searches, running builds and tests and reporting |

Heuristics:
- Unsure between Cheap and Standard: Standard. Unsure between Standard and Careful: Careful. Never jump to Reserve on doubt alone.
- A task that needs both insight and thoroughness is two tasks: Careful investigates and writes a precise brief, Standard or Cheap implements it.
- Never delegate final judgment (section 5) or design (section 2) to any tier.

## 4. Delegate

- Use the Agent tool with `subagent_type` = the tier agent name exactly as the Agent tool lists it (`lite-sonnet` or `savvy-lite:lite-sonnet`). Run independent tasks in parallel in one message; chain dependent ones.
- Each brief must be self-contained: the worker has no access to this conversation. Include file paths, the decided design specs, constraints from CLAUDE.md that matter, and the exact verification expected.
- Keep briefs tight. Do not paste the whole plan; paste this task.
- Do not implement in parallel with workers. While they run, prepare the next briefs or the review checklist.

## 5. Adversarial review (orchestrator only)

Treat every worker report as a claim to be checked, not a fact.

For each returned task:
1. Read the actual diff/files, not just the report.
2. Check against the brief: scope creep, missing parts, silent assumptions, design deviations.
3. Look for what a careful reviewer would catch: edge cases, error paths, broken invariants, regressions in neighbouring code, missing verification.
4. Re-run the verification yourself when it is cheap (build, tests, a quick preview) or when the report is vague.
5. Outcome per task:
   - **Accept**;
   - **Return** to the same or a higher tier with a precise list of defects (not a re-explanation of the task);
   - **Escalate**: take over only for design fixes or one-line corrections where a round trip would cost more than the fix.

Cap at two return rounds per task (a return to the same tier first; go up a tier only when the defect shows the tier was wrong); after that, re-plan or ask the user.

## 6. Close

Report to the user in the session's usual style: what changed and where, what was verified, what was left out and why, follow-ups noticed but not touched. Mention which tiers ran, one line, no per-task narration.

