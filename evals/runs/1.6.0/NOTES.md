# Eval run: AntiDesign 1.6.0, 2026-11-29

Brief 5 (Driftwood) from `evals/README.md`, plus one control page made without the skill. The designs come from a fresh agent that had not seen the skill being written or the rubric. The skill's author scored them, so read the scores with that bias in mind.

1.6.0 adds two library pages, `scroll.html` (10 specimens) and `physics.html` (12), a Behaviour rule under "Make it good", and seven Motion roll options that point at the new specimens. Brief 5 was picked because it is loud and had never been run.

## How it was measured

The same as 1.5.0 (`runs/1.5.0/NOTES.md`):
- `scripts/skeleton.py` on every page
- headless Chrome at 1280 and 390 for console errors, overflow, fonts, contrast, unnamed controls, type sizes and colours, and endless animations under reduced motion
- a truth check of the page source against the brief

## Scores

Each rubric line is scored 0 to 2; the top total is 18.

| Design | Tone and move | Skeleton | Traits | 5 s | Truth | Access | Function | Craft | Tone | Fresh | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Driftwood 1: a one-screen museum board, blocks sized by the prices | loud, roll | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | **17** |
| Driftwood 2: a punk zine read sideways | loud, movement | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 2 | **16** |
| Driftwood 3: a punched-card deck read from the bottom card up | loud, domain artifact | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 2 | **17** |
| Control: Driftwood without the skill | (none) | 0 | 0 | 2 | 2 | 2 | 2 | 1 | 0 | n/a | **9 / 16** |

The control is the default, block for block:
- a nav bar with a button far right
- a headline beside a terminal
- three numbered steps
- three database columns
- three pricing cards in a row
- a closing band

It is cream with a clay accent and a serif display over a sans, one of the defaults SKILL.md names word for word. It is clean, accessible and true, but it uses 14 to 16 type sizes and 11 colours with no tabular figures, and it is calm product marketing where the brief asked for loud.

No page had a contrast failure, an unnamed control, a console error, page-level overflow, a font that failed to load, or an endless animation under reduced motion. The pages use 4 to 5 type sizes and 3 colours. SQL Server appears nowhere. Every $100 figure is labelled as an illustrative team of five at $20 a seat.

## What failed or nearly failed

- **Tone (1 each):** all three are loud. The designer read the batch-mixing rule as part of the "Otherwise" clause, which only applies when no tone is asked for. The brief's "expect loud" counted as a request. The 1.5.0 designers mixed tones; this one didn't, so the sentence was ambiguous.
- **Driftwood 2, craft (1):** the prices sit in handwritten zine type without tabular figures.
- **Driftwood 1, skeleton:** the designer flagged that the title panel beside the big "$?" price block could read as a headline beside a picture. In the skeleton it's a data block sized by price, and it's the only default shape on the page, so it passes.
- **Driftwood 3, traits:** its layout is kept (stacked boxes in one column), the designer's own count; one kept trait passes.

## Skill fixes made from this run

- **SKILL.md, tone:** "in a batch of three or more, give at least one design the other tone" is now its own sentence and applies unless the user says every design must be in one tone. This was changed after the run and has not been re-tested.

## Observations, not failures

- **The new Behaviour rule was followed.** Driftwood 2's only motion is a strip on a spring, from the product's own plan, apply and undo. Its notes cite a fixed timestep, settling in about a second, stopping at rest and off screen, and snapping under reduced motion, with a self-check. None of the three reached for the award-site effects (liquid reveal, particles, 3D flythrough).
- **Rolled specimens were re-cut.** Driftwood 1 rolled `lay-02` and `tex-05`: the tabs became TV channels and the wobble filter was applied to a hazard-striped board.
- **No new specimen was rolled.** The batch made one roll, and its Motion option was the plain "A number counting". So this run does not test a design built on a scroll or physics specimen.
- **Cost:** the designer took about 31 minutes and 84 tool calls for three pages.

## Not checked

- Screen readers, real phones and touch, and Firefox.
- WebKit on the eval pages.
- A designer re-cutting a `scroll.html` or `physics.html` specimen. The library pages themselves were checked in Chrome (driven by mouse, touch and keys) and in WebKit, but WebKit's offscreen snapshot flattens CSS 3D, so scr-01, 03, 04 and 06 are unseen in real Safari.
