# harness-builder

A Claude Code skill that **builds a project-tailored harness from scratch** by directly analyzing the target project's layer/concern separation.

For Korean: see [README.ko.md](./README.ko.md). For the full repo overview, see the [top-level README](../../README.md).

## What it provides

| Skill | Purpose | Trigger |
|-------|---------|---------|
| `harness-builder` | Run the 8-phase build to derive rules, generate `review-gate.sh`, wire the hook, and write the skill bodies. | `/harness-builder` |

## Output (written into the target project)

```
.claude/
├── settings.json
├── hooks/inject-context.sh
├── scripts/review-gate.sh
└── skills/
    ├── project-rules/SKILL.md
    └── harness-engineering/SKILL.md

docs/conventions/<rule>.md   # one file per derived rule
```

## Trigger keywords

Korean / English: `harness 만들어`, `build harness`, `harness 셋업`, `프로젝트 룰 추출`, `review gate 깔아줘`, `harness-builder`.

## How it differs from a `.claude/` template

A template enforces *someone else's* rules. This skill reads *your repo* and only introduces rules whose violations are actually present (or whose existence the user explicitly recommended). Every rule comes with a `file:line` citation, and every patch the build applies forces a return to Phase 1 to re-verify side-effects.

## When to use it

- Starting Claude Code work on a project that doesn't yet have a `.claude/` setup.
- Rebuilding an existing `.claude/` after the project structure changed significantly.
- You want rules tied to actual code in your repo, not abstract conventions.

## When to skip it

- Single-file utilities or one-shot scripts — the harness is overkill.
- Projects where you've already built and curated a `.claude/` you trust.
- Repos with no clear layering (the fact-check loop needs structure to grip on).
