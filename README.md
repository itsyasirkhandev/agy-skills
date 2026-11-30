> This README is written by AI.

# agy-skills

This repository stores the 15 global skills installed for Google Antigravity in `~/.gemini/config/skills/` and the global [AGENTS.md](instructions/AGENTS.md) rules file in [instructions](instructions/). Each skill folder contains a `SKILL.md` instruction file along with any supporting scripts, guides, or reference docs that the skill uses.

Antigravity reads each skill's name and description at session startup and loads the full instructions when a coding, UI design, copywriting, testing, or GitHub task matches.

## Installing and using skills

Antigravity discovers machine-wide skills in `~/.gemini/config/skills/` and project-scoped skills in `.agents/skills/` at a repository root. Project skills take precedence when both define the same name.

Clone this repository and copy the 15 skill folders into your global skills directory, excluding `instructions/`:

```bash
git clone https://github.com/itsyasirkhandev/agy-skills.git
mkdir -p ~/.gemini/config/skills
for dir in agy-skills/*/; do
  [ "$(basename "$dir")" = "instructions" ] && continue
  cp -r "$dir" ~/.gemini/config/skills/
done
```

To install a single skill instead, copy its entire directory rather than `SKILL.md` alone. Several skills read sibling directories such as `references/`, `scripts/`, `guides/`, or `evals/` at runtime.

## Global instructions

[instructions/AGENTS.md](instructions/AGENTS.md) holds the global `AGENTS.md` rules for Antigravity. Copy it to `~/.gemini/config/AGENTS.md` and `~/.gemini/AGENTS.md` to apply these rules across every workspace:

```bash
mkdir -p ~/.gemini/config
cp agy-skills/instructions/AGENTS.md ~/.gemini/config/AGENTS.md
ln -sf ~/.gemini/config/AGENTS.md ~/.gemini/AGENTS.md
```

## Included skills

### UI, accessibility, and web standards

- [antislop](antislop/) checks UI code, layout, and copy against 40 rules across three tiers and requires a pass or fail delivery report.
- [antislop-design](antislop-design/) audits HTML, CSS, Tailwind, and React interfaces using a pattern ban filter, reference catalogues, and a Python CSV design-system search script.
- [antislop-human](antislop-human/) covers WCAG contrast, keyboard navigation, focus states, and mobile zoom, and ships a Python contrast checker in `contrast-check.py`.
- [modern-web-guidance](modern-web-guidance/) queries current HTML, CSS, forms, accessibility, security, and client-side JavaScript guides through the `modern-web-guidance` CLI before you write browser code.
- [responsive-design](responsive-design/) classifies layout failures across screen sizes and selects a bounded strategy built on mobile-first rules, breakpoints, container queries, and reflow checks.

### Copy and prose

- [antislop-copywriting](antislop-copywriting/) pairs with `antislop` to replace AI phrasing, fabricated claims, em dashes, and generic CTAs with direct prose.
- [unslop](unslop/) removes common AI writing tells from prose using numbered editing rules.

### Code, testing, and verification

- [typescript-best-practices](typescript-best-practices/) enforces type safety in `.ts` and `.tsx` files with discriminated unions, branded types, `unknown`, `satisfies`, and schema validation.
- [tdd](tdd/) focuses bug fixes on a regression test that fails before the fix and passes after it when a cheap local test path exists.
- [create-verification-skill](create-verification-skill/) inspects a codebase and writes a project-local `verify-<app>` skill that launches, drives, and captures evidence for real user flows.
- [maintain-verification-skill](maintain-verification-skill/) audits an existing verification skill against source code and live app behavior, then opens at most one pull request for confirmed fixes.

### GitHub pull requests

- [file-pr](file-pr/) opens pull requests with problem-first descriptions, local diff reviews, and secret checks before submission.
- [babysit-pr](babysit-pr/) monitors an open pull request for CI results and review bot comments until it is ready to merge.
- [leaving-pr-comments](leaving-pr-comments/) prefixes agent-authored GitHub PR and review comments with an attribution callout and keeps replies direct.

### Subagent prompts

- [writing-for-subagents](writing-for-subagents/) structures subagent dispatch prompts with explicit trigger conditions and minimal context overhead.

## Upstream sources

- `antislop`, `antislop-copywriting`, and `antislop-human` come from `miqdadbadjuber/anti-slop`.
- `antislop-design` comes from `Vanszs/AntiSlopUI`.
- `modern-web-guidance` comes from `GoogleChrome/modern-web-guidance`.
- `babysit-pr`, `file-pr`, and `leaving-pr-comments` come from `t3dotgg/tstack`.
- `create-verification-skill`, `maintain-verification-skill`, `tdd`, `typescript-best-practices`, and `unslop` come from `backnotprop/pstack`.
- `responsive-design` and `writing-for-subagents` come from `itsyasirkhandev/skills`.
