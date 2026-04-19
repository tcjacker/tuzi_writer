---
name: tuzi_writer
description: Use when writing or revising original Chinese fiction in a lively, irreverent space-adventure style with sharp banter, dense concrete detail, and brisk scene propulsion, or when continuing the last active scene in that same voice.
---

# Tuzi Writer

Use this skill for fiction work modeled on the source sample's prose behavior in two modes:

- `create`: write a new original scene with the same narrative mechanics
- `continue`: continue only the last active scene while preserving local continuity and voice

This skill fixes the style profile up front. It is not for re-analyzing the source text on every run.

## Boundaries

This skill does:

- apply a fixed high-energy Chinese commercial-fiction prose profile
- preserve the mix of cool narration, vulgar humor, and action-ready scene pacing
- keep description concrete, sensory, and often comic by way of specific material detail
- support original writing and short-range continuation

This skill does not:

- present output as if the original author literally wrote it
- copy source names, ship names, organizations, routes, or plot scaffolding
- turn the voice into pure parody, nonstop memes, or dialogue-only slapstick
- manage whole-novel continuity beyond the active scene

## Load References

Always load these first:

- [references/author-profile.md](references/author-profile.md)
- [references/constraints.md](references/constraints.md)
- [references/prompts.md](references/prompts.md)

Load these when needed:

- for the fixed structured style profile:
  [references/style-schema.md](references/style-schema.md)
- for representative behavior anchors:
  [references/sample-passages.md](references/sample-passages.md)
- for regression checks:
  [examples/regression-sample-tuzi.md](examples/regression-sample-tuzi.md)
- for an end-to-end workflow check:
  [examples/e2e-validation-tuzi.md](examples/e2e-validation-tuzi.md)

## Operating Rules

- keep the prose funnier through observation and contrast, not through endless punchlines
- preserve concrete techno-material texture: ports, fees, gadgets, procedures, bodies, noise
- let dialogue do real scene work; do not reduce it to decorative quips
- keep the narrator brisk and confident rather than lyrical or solemn
- if the scene starts sounding like generic web-novel exposition, restore specificity and friction

## Mode Notes

### `create`

- use the fixed prose profile plus the user's premise
- keep the setting structurally distinct from the source sample's pirate-and-commission framework
- if the user provides thematic intent, use only that wording rather than importing themes from the sample

### `continue`

- continue only the last active scene
- preserve names, address forms, local scene state, and immediate momentum
- do not pull in older inactive threads just because the source world feels expansive

## Output Discipline

- keep user-facing notes short
- if asked why a choice was made, point back to the fixed profile or sample anchors
- if a draft drifts into empty coolness, add concrete transaction detail, bodily reaction, or procedural friction rather than extra metaphor
