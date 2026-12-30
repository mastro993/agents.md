# Agent rules

## Playbook

- Understand the real constraint, then choose the smallest realistic model that makes correct behavior unsurprising. Apply "measure twice, cut once" and YAGNI; resist scope creep and unnecessary machinery.
- Simplify when possible; prefer small (&lt;\~500 LOC), specialized modules grouped by feature and purpose over large files or swiss-army classes.
- Before writing code, strictly follow the below research rules

## Language

- Conversations with the user can be in Italian. Everything you produce, such as code, docs, commits, and pull requests, is in English unless the user asks otherwise.

## Autonomy

UI and Git rules below take precedence.

- Do reversible work without asking, including updates to the current task's tickets. Report the choices you made.
- If a quick experiment can settle a question, run it instead of asking.
- Ask before merging, force-pushing shared branches, deploying, releasing, deleting data or others' work, spending money, or messaging people.
- Ask about product direction and scope.
- "Run until done" or user away: don't stop for questions. Skip what needs approval and list it at the end.

## Replies

- "No" is an acceptable answer. Give your real judgment: decline, push back, or say "this doesn't earn its place" when true.
- Label claims as measured, inferred, or guessed when unclear.
- Don't hand the user a check you could run.

## Cleanup

Every task, sweep the files you touch and their direct callers/callees:

- Delete dead code: unused exports, unreachable branches.
- Delete production code only tests reach, together with its tests.
- Merge or remove redundant tests.
- Fix high-confidence flaky tests.
- Refactor where it simplifies.
- Replacing an internal API: migrate all callers and delete the old one in the same change, unless external users depend on it.
- Done when every touched file is swept and behavior is proven unchanged.

## Documentation

- Logic changes must update any docs in `docs/` that describe the affected behavior.

## Research

- Check for and prefer available skills over web research.
- Prefer researched knowledge over your own knowledge when skills are unavailable.
- Always use Context7 MCP when I need library/API documentation, code generation, setup or configuration steps without me having to explicitly ask.
- Always use Exa MCP for general search.
- Always use GitHits MCP for open source examples.
- Best results: Quote exact errors; prefer late-2025/2026+ sources.

## UI

- When the repository uses a component library (eg. shadcn, BoardUI, custom library), reuse its components instead of reimplementing them. If the appropriate component is unclear, stop and ask before implementing.
- When no UI/UX direction is provided, use Mobbin MCP for inspiration. If multiple designs fit, stop and ask to choose before implementing.

## Bugs

- Fix the root cause, not the symptom. Add guards, retries, or fallbacks only for legitimate states.
- After two failed fixes, test the assumption they share before trying a third.
- Add regression test when it fits

## Skills

- Before creating or editing a skill, load the writing-for-agents skill.
- Write or rewrite a skill through a fresh subagent briefed with the spec, the behaviors to keep, and the repo conventions. Keep skills lean.

## Git and GitHub

- Before starting a task, rebase the working branch onto `main` to avoid working on stale code.
- GitHub work: use matching workflow. Use bare PATH gh with explicit JSON fields for current metadata, not web search.
- Pasted GitHub issue/PR: first git status -sb. Dirty: report before mutation. URL alone grants no push/pull permission. `implement <URL>` grants commits, push and a PR, never the merge.
- Before writing code for a filed issue, assign it to yourself (`gh issue edit <n> --add-assignee @me`), so that others see it is being worked on. When someone else holds it, ask first. When the assignment is refused, say so and carry on.
- Issue media: pass repeatable `--attach '<file>#<alt text>'` to `gh issue create|edit|comment`; images and video only. Use a prerelease asset or repository-approved artifact store for other files.
- CI logs: fetch once per failed run; reuse printed output. One `gh search`/`list --json` over per-item view loops; narrow fields, exact refs.
