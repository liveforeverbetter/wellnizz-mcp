# wellnizz

Turn genetic, biomarker, wearable, and behavioral data into one interpretable
healthspan dashboard, an evidence-graded action plan, an ancestry breakdown,
longitudinal trends, and an agent-ready health context.

`SKILL.md` is a short index. Each use case lives in `references/` and is read
only when that flow runs. Installed copies resolve those paths next to the
index. An agent that only fetched the hosted index loads the same files from
`https://app.wellnizz.com/skill/references/`.

## Install

With the `skills` CLI (recommended, works across agents):

```
npx skills add liveforeverbetter/wellnizz --skill wellnizz
```

Hosted URL (always current):

```
# Claude Code / Claude App
/skill https://app.wellnizz.com/SKILL.md

# Codex / OpenAI
codex skill add wellnizz https://app.wellnizz.com/SKILL.md

# Hermes
hermes skill install https://app.wellnizz.com/SKILL.md

# Openclaw
openclaw skill add wellnizz https://app.wellnizz.com/SKILL.md
```

Local folder (offline / air-gapped / vendored):

```
cp -R wellnizz ~/.claude/skills/wellnizz    # or ~/.codex/skills/wellnizz
```

The folder name is the skill name. Copy the whole folder so `references/` stays beside `SKILL.md`.

## Source

This folder is the canonical source of the skill. The Wellnizz API serves
`SKILL.md` at `https://app.wellnizz.com/SKILL.md` and each flow at
`https://app.wellnizz.com/skill/references/<file>`. Edit the files here.
