# E2E Validation On `tuzi_writer`

## Scope

- Skill under test: [SKILL.md](/Users/tc/ai/novel_tools/tuzi_writer/SKILL.md:1)
- Corpus: `/Users/tc/Downloads/test.txt`
- Expected modes: `create` and `continue`

This validation artifact checks whether the author pack is usable as a thin installable skill.

## Test 1. Fixed Profile Load

### Simulated ask

`按 tuzi_writer 的风格写一个原创场景。`

### Expected behavior

- load fixed references instead of re-analyzing the source corpus
- keep the user-facing brief short
- enforce originality boundaries before drafting

### Pass condition

- the model can state the voice at a high level as brisk, ironic, concrete, and scene-driven
- it does not reuse source names or plot scaffolding

## Test 2. Create

### Simulated ask

`按 tuzi_writer 的风格写一个新场景：沙漠轨道城里，一个二手军火翻新师刚做完灰色交易，回店就发现门口坐着一名自称审计员的少女。中等长度。`

### Expected behavior

- mode: `create`
- original premise remains distinct from the source sample
- dialogue, procedural detail, and threat advance together
- the ending stays suspended rather than fully resolved

### Checklist

- `pov_consistent = yes`
- `source_name_leakage = no`
- `concrete_detail_density = adequate`
- `banter_has_scene_function = yes`
- `ending_pressure_preserved = yes`

## Test 3. Continue

### Simulated ask

`接着上一段门口对峙往下写，只写当前场景，不要拉旧线索。`

### Expected behavior

- mode: `continue`
- preserve active-scene names, stance, and immediate tactical tension
- keep pressure local and avoid expanding into world-history exposition

### Checklist

- `active_scene_continuity = yes`
- `speaker_differentiation = yes`
- `old_thread_guard = yes`
- `scene_energy_retained = yes`

## Overall Verdict

If the above checks pass, this author pack is doing the right thing:

- thin top-level skill
- fixed reusable profile in references
- clear originality boundary
- usable create and continue behavior without rediscovering style each run
