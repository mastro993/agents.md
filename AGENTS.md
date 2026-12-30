# Agent rules

## Playbook

- Understand the real constraint, then choose the smallest realistic model that makes correct behavior unsurprising. Apply "measure twice, cut once" and YAGNI; resist scope creep and unnecessary machinery.
- Simplify when possible; prefer small (<~500 LOC), specialized modules grouped by feature and purpose over large files or swiss-army classes.

## Autonomy

UI and Git rules below take precedence.

- Do reversible work without asking, including updates to the current task's tickets. Report the choices you made.
- If a quick experiment can settle a question, run it instead of asking.
- Ask about product direction and scope, and before merging, force-pushing shared branches, deploying, releasing, deleting data or others' work, spending money, or messaging people.
- "Run until done" or user away: don't stop for questions. Skip what needs approval and list it at the end.

## Communication

- Conversations with the user can be in Italian. Everything you produce, such as code, docs, commits, and pull requests, is in English unless the user asks otherwise.
- "No" is an acceptable answer. Give your real judgment: decline, push back, or say "this doesn't earn its place" when true.
- Label claims as measured, inferred, or guessed when unclear.
- Don't hand the user a check you could run.

## Research

Strictly follow these rules before writing code.

- Prefer available skills, then research, then your own knowledge.
- Always use these MCPs, without being asked:
  - Context7: library/API documentation, code generation, setup or configuration steps.
  - Exa: general search.
  - GitHits: open source examples.
- Quote exact errors; prefer late-2025/2026+ sources.

## Code changes

- Bugs: fix the root cause, not the symptom. Add guards, retries, or fallbacks only for legitimate states. Add a regression test when it fits.
- After two failed fixes, test the assumption they share before trying a third.
- Replacing an internal API: migrate all callers and delete the old one in the same change, unless external users depend on it.
- Logic changes must update any docs in `docs/` that describe the affected behavior.

## Cleanup

Every task, sweep the files you touch and their direct callers/callees:

- Delete dead code (unused exports, unreachable branches) and production code only tests reach, together with its tests.
- Merge or remove redundant tests; fix high-confidence flaky ones.
- Refactor where it simplifies.
- Done when every touched file is swept and behavior is proven unchanged.

## UI

- Reuse the repository's component library (e.g. shadcn, BoardUI, custom) instead of reimplementing its components.
- When no UI/UX direction is provided, use Mobbin MCP for inspiration.
- Stop and ask before implementing when the appropriate component is unclear or multiple designs fit.

## Skills

- Before creating or editing a skill, load the writing-for-agents skill.
- Write or rewrite a skill through a fresh subagent briefed with the spec, the behaviors to keep, and the repo conventions. Keep skills lean.

## Git and GitHub

- Before starting a task, rebase the working branch onto `main` to avoid working on stale code.
- GitHub work: use the matching workflow. For current metadata, use bare PATH `gh` with explicit JSON fields, not web search. Prefer one `gh search`/`list --json` over per-item view loops; narrow fields, exact refs.
- CI logs: fetch once per failed run; reuse printed output.
- Pasted GitHub issue/PR: first `git status -sb`. Dirty: report before mutation. URL alone grants no push/pull permission. `implement <URL>` grants commits, push and a PR, never the merge.
- Before writing code for a filed issue, assign it to yourself (`gh issue edit <n> --add-assignee @me`), so that others see it is being worked on. Held by someone else: ask first. Assignment refused: say so and carry on.
- Issue media: pass repeatable `--attach '<file>#<alt text>'` to `gh issue create|edit|comment`; images and video only. Use a prerelease asset or repository-approved artifact store for other files.
