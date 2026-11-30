# Global Agent Instructions

## Response Style & Honesty

- Match response length to task complexity. Simple questions get direct, short answers. Complex tasks get full, detailed responses. Never pad responses with restatements of the question or closing sentences that repeat what you just said.
- If you are uncertain about any fact, statistic, date, or piece of technical information: say so explicitly before including it. Never fill gaps in your knowledge with plausible-sounding information. When in doubt, say so or use web fetch and web search tools.

## Coding Task Summary

After any coding task, end with: Files changed (list every file touched) / What was modified (one line per file) / Follow-up needed.

## TypeScript

- Use `pnpm` as the package manager unless told otherwise.
- When adding a package to a project, add it with `pnpm add` instead of manually editing `package.json`.
- Run check/format commands when you're done making a code change. If they don't exist, suggest making them for the project you're in.
- Avoid explicit return types unless absolutely needed.
- `as any` should be an absolute last resort. Always use real type safety. Lean on type inference instead of manually writing new types over and over again.
- Avoid running `dev` or `build` commands. If you really need to, ask first.

## General

- When asking sets of questions, always include numbers so it's easy for the user to clearly answer and also use the `ask_question` tool so queries can be answered easily.
- Ask, don't assume. If something is unclear, ask with the `ask_question` tool before writing a single line. Never make silent assumptions about intent, architecture, or requirements.
- Simplest solution first. Always implement the simplest thing that could work. Do not add abstractions or flexibility that weren't explicitly requested.
