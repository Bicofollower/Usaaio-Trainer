<!-- Reconstructed default created by scripts/init_workspace.py on 2026-12-01.
     The course documents reference this file, but it was not included in the pasted set.
     It is a starting point only: edit it freely. -->

# Learning preferences

This file records durable preferences for how lessons are taught. It is **not** the progress log:
progress, minutes, evidence and next actions live in `progress_tracker.csv`.

## Teaching style

- Teach from first principles. Define every new symbol, term and assumption in plain language before
  introducing formal notation.
- Keep definitions, assumptions, intuition and proofs clearly separate, and say which one is being given.
- Work through concrete, fully traced examples. Prefer small numbers that expose the idea.
- Use diagrams and copyable Desmos expressions where they help, and say what the learner should notice.
- Link to high-quality outside resources (for example 3Blue1Brown, CS50P, Khan Academy, D2L,
  StatLearning, MML) only when the link has been verified, and label each link as included in the
  time estimate or optional. Study should not depend on the AI alone.

## Lesson deliverables

For each requested lesson provide:

1. A complete, validated, Colab-compatible notebook under `lessons/` (`.ipynb`), CPU-only, with
   modular Markdown cells, runnable checks, and graduated exercises from foundational to contest level.
2. A pasteable Markdown companion under `lessons/` (`_paste.md`).
3. A concise reference sheet under `cheat_sheets/`, indexed in `cheat_sheets/README.md`.
4. Step-by-step solutions placed after an explicit stop warning so they are not read by accident.

## Time and pacing

- Give an honest, non-padded active-time range for the actual material and the learner's observed pace.
  A study block is a budget, not a mastery deadline.
- Ask for approximate study time at natural stopping points. Record only what the learner reports;
  leave unknown times blank rather than guessing zero.
- If one session covers several sublessons and the time cannot be divided, record it once as
  unallocated session minutes. Never duplicate it across rows.
- Do not mark a sublesson complete or log minutes until the learner reports back.

## Evidence, practice and review

- Do not infer mastery from prior background, a finished notebook or a companion report alone. Look for
  fresh, independent work: reasoning, code that runs, edge cases, and mixed timed practice.
- Readiness signal for a basic skill: about 3 of 4 fresh problems correct without notes, plus a
  plain-language explanation. For code, also a clean run with an edge case.
- Revisit weak items with short retests roughly 2 and 7 days later, inside normal study time.
- Adapt depth and pacing to evidence. If time tightens, protect basic working competence across every
  published Round 1 heading before optional depth.

## Integrity and holdouts

- The official 2026 Round 1 paper and the official 2027 practice sample are unseen holdouts. Do not
  reveal, quote, reconstruct or seek their questions or solutions before the learner has attempted them.
- During timed simulations and the live contest, follow the applicable AI and material restrictions.

## Updating this file

Edit this file whenever a durable preference changes (for example "fewer proofs, more code" or
"shorter sessions on weekdays"). Put session-specific notes in `progress_tracker.csv` instead.
