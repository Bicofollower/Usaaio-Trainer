# Reusable lesson generation prompt

Use this prompt in the main tutor chat (or in a new chat with access to your workspace files) whenever you are ready to request the next topic or sublesson.

---

Please prepare the next USAAIO lesson following `complete_topic_syllabus.md`, `learning_preferences.md`, and my current status in `progress_tracker.csv`:

1. **Check prerequisites & familiarity:** Check `progress_tracker.csv` for my baseline diagnostic and prior topic notes. If my familiarity with this topic is not yet recorded, ask me briefly what I already know before assuming either zero knowledge or mastery.
2. **First-principles teaching:** Define every new symbol, term, and assumption explicitly in plain language before formal notation. Distinguish definitions, assumptions, intuition, and proofs. Include concrete traced examples, visual diagrams or copyable Desmos expressions where helpful, and verified direct links to outside resources (such as specific 3Blue1Brown videos, CS50P lectures, Khan Academy, D2L, StatLearning, or MML chapters) with a note on whether they are optional or included in the time estimate.
3. **Deliverables:**
   - A complete, validated Colab-compatible notebook saved under `lessons/` (`.ipynb`) with modular Markdown cells, runnable code checks (CPU-compatible), graduated independent exercises from foundational to contest-level difficulty, and step-by-step solutions separated after an explicit stop warning.
   - A pasteable Markdown companion (`_paste.md`) under `lessons/`.
   - A concise, accurate reference sheet saved under `cheat_sheets/` and indexed in `cheat_sheets/README.md`.
4. **Holdout safety:** Do not reveal or reproduce questions/solutions from the reserved 2026 Round 1 paper (`uploads/usaaio-2026-round-1-problems.pdf`) or the 2027 sample (`https://contest.usaaio.org/practice`).
5. **Realistic time range:** Give an honest, non-padded active time range calibrated to the actual material and my observed pace. Do not mark sublessons complete or log minutes in `progress_tracker.csv` until I report back.

**Requested topic / sublessons:** [e.g., Topic 01: Exponents and logarithms (1.1–1.7)]
**My available study block today:** [optional, e.g., 60–90 minutes]
**What I already know about this topic:** [optional]
