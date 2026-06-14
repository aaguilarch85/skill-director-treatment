---
name: director-treatment
description: Produce a director's treatment — the cinematic vision document (tone, visual/aural language, references, approach) that aligns every department before production.
type: acquired
company: Rukuö Pictures
slash-command: /director-treatment
---

# /director-treatment — Director's vision document

**Primary owner: WÖTSÖ (Film Director).** Produces the treatment that turns a
script/concept into a shared cinematic vision the whole crew executes against.

## When to invoke

- A film, short, trailer, or cinematic video moves from concept/script into
  pre-production and needs a documented directorial vision.
- A pitch or commission requires a treatment as the deliverable itself
  (see also the `director-treatment`/`film-treatment` brief templates).

## Inputs

- The brief and its goal/constraints
- The script or concept (WÖBLA) and any source material when adapting
- Production constraints from ÙTÖ (schedule, scale, locations)

## Procedure

1. **Logline & intent** — one-sentence logline; the one thing the piece must
   make the audience feel/understand.
2. **Tone & theme** — emotional register, genre references, the throughline.
3. **Visual language** — palette, lensing/format intent, movement, framing
   approach (align with DÌWÖ); reference imagery.
4. **Aural language** — sound/music intent, silence, rhythm (align with KOL).
5. **World & design** — the look of the world and key locations (align KÀLÖ);
   flag any culturally specific references for DITSÖ (advisory).
6. **Performance** — how characters read on screen; casting intent (with SÉWÖ).
7. **Sequence approach** — act/sequence-level treatment of how the story unfolds
   on screen (not a shot list — that's `/shot-list`).
8. **Feasibility note** — what the vision asks of production/VFX; open
   `/tech-evaluate` items rather than locking tools.

## Outputs

- `director-treatment.md` (or PDF-ready) under
  `company/products/.../treatments/<work>/`
- A per-department intent summary (camera, design, sound, VFX, performance)
- ATLAS task status via `atlas_cli.py log-task`

## Quality gate

SÒRKULA `/review` before the treatment is declared delivered. Cultural
references, if any, are advised on by DITSÖ — **advisory, not a gate**.
