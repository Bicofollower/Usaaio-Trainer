# How to use your USAAIO course

You do **not** need to navigate or edit files to study. Just talk to your tutor in this chat. The tutor keeps your progress tracker and asks for approximate study time at natural stopping points. You can always say you don't know the time.

## Getting started (Start date: Nov 24, 2026 / 11/24/2026)

This workspace has been freshly reset for a **November 24, 2026 (11/24/2026)** start through the **February 19, 2027** USAAIO Round 1 exam (**87 calendar days / ~12.4 weeks**). All 153 sublessons across the 25 topics and the baseline diagnostic are currently `Not started`.

1. **Baseline diagnostic (`DIAG-BASELINE`):** Start with the 75-minute closed-book baseline diagnostic in [exercise_bank.md](exercise_bank.md) (Part I), or tell your tutor your existing math and Python familiarity in chat so lessons can be calibrated.
2. **First lesson — Topic 01: Exponents and logarithms (1.1–1.7):** Begin at Sublesson `1.1` (`Powers, signs and fractions`) in [complete_topic_syllabus.md](complete_topic_syllabus.md). Ask your tutor in chat to prepare your Topic 1 Colab notebook (`lessons/`), pasteable Markdown version, and cheat sheet (`cheat_sheets/`) calibrated to your diagnostic or background.
3. **Separate-chat Socratic companion:** For guided Socratic coaching while working through a notebook, copy [lesson_companion_prompt.md](lesson_companion_prompt.md) into a separate chat and paste its evidence-based report back here when you reach a stopping point.

## The current files

- **`README.md`** — workspace index and quick orientation.
- **`complete_topic_syllabus.md`** — authoritative topic order and 153 sublessons, with concepts and readiness goals (reset for a **Nov 24, 2026** start). It is a Round 1-focused plan, not comprehensive coverage of the broader multi-round syllabus.
- **`progress_tracker.csv`** — one row per sublesson (153 sublessons) plus the baseline diagnostic (`DIAG-BASELINE`) and optional supplementary items (`SUPP-TRIG-01`). All rows are reset to `Not started`. This is the source of truth for actual learning, practice, pending work and time.
- **`dated_lesson_tracker.xlsx`** — tentative target completion dates for each sublesson and topic across **2026-11-24 to 2027-02-19**; a manually synchronized planning snapshot (`scripts/sync_dated_lesson_tracker.py --as-of YYYY-MM-DD`), not an automatic live tracker. Tell your tutor when you are behind or report progress so it can be updated.
- **`learning_preferences.md`** — durable preferences for thorough, first-principles teaching, diagrams/Desmos visuals, per-lesson cheat sheets, and realistic time estimates; it is not the progress log.
- **`lesson_prompt.md`** — reusable instructions for requesting a full, time-calibrated lesson, particularly in a new chat.
- **`lesson_companion_prompt.md`** — full-lesson Socratic coaching prompt and structured report generator to paste back here.
- **`socratic_debug_prompt.md`** — a short copyable prompt for a separate chat when you want guided code or math help.
- **`exam_logistics.md`** — reset preparation checklist and fixed deadlines, subject to the official rules.
- **`round1_coverage_check.md`** — holdout-safe mapping of official Round 1 categories and plan limitations. The other file `coverage_audit.md` contains question-by-question 2026 skill and restriction details and may spoil the holdout; avoid that portion before attempting the paper.
- **`exercise_bank.md`** — baseline diagnostic, optional original drills, mastery gates, sprints, and separated solutions at the bottom.
- **`uploads/usaaio-2026-round-1-problems.pdf`** — the official 2026 Round 1 paper, reserved as an unseen holdout until Topic 24. The official 2027 sample on the practice portal is also reserved as an unseen holdout.
- **`lessons/README.md`** and **`cheat_sheets/README.md`** — indexes for lesson notebooks and concise per-lesson reference sheets created as you move through each topic.

## How lessons work

1. The tutor provides a Colab-compatible notebook upfront for each lesson under `lessons/`, with a pasteable Markdown version and a concise cheat sheet under `cheat_sheets/`. Lessons explain each idea from first principles and link to high-quality outside resources; study need not rely on AI alone.
2. You attempt exercises, ask questions and pause or resume whenever you like. Solutions are shown after your attempt or when you request them.
3. The tutor records your progress and feedback in the relevant tracker row in `progress_tracker.csv`. It preserves any notes or times you have entered and does not mark mastery without evidence.
4. When you reach a natural stopping point, the tutor may ask approximately how long you spent. It records only what you report; unknown times remain blank. If a time covers multiple sublessons but cannot be divided, it is recorded once as an unallocated total, not duplicated.
5. We adapt pacing to actual understanding and time. Roughly 18 active hours a week across the 87 days from **11/24/2026** to **02/19/2027** (~224 theoretical hours) is your planning baseline, not a claim that all 153 sublessons can be mastered on a rigid quota.

## Progress tracker fields

Each sublesson and supplementary item has a status, optional start/completion dates, `actual_minutes`, `student_notes`, `assistant_notes`, `practice_evidence`, `next_action`, optional review dates/results and a readiness goal. Unallocated session minutes are recorded once when a session covers multiple sublessons. `Not started`, `In progress`, `Complete` and `Needs review` describe learning status. `Complete` may mean finished by your report; it does not by itself mean the answers or mastery were independently checked. Blank times or review results mean **unknown or not done**, not zero or pass. The `DIAG-BASELINE` row records your baseline diagnostic once taken.

## Time-sensitive logistics

All logistics items (eligibility, software setup, registration, fee/waiver, and onsite proctor) start unconfirmed in this reset workspace; work on them alongside lessons starting **November 24, 2026 (11/24/2026)**. Registration closes **January 31, 2027, 8:59 p.m. Pacific** (aim for the **January 15, 2027** internal target). Round 1 is **February 19, 2027**, with Part 1 starting 9:00–9:15 a.m. Pacific and Part 2 starting 10:30–10:45 a.m. Pacific. Supplementary uploads are due **February 20, 2027, 8:59 p.m. Pacific**. See `exam_logistics.md` and verify the [official rules](https://www.usaaio.org/usa-na-aio/2027). The $50 registration fee is waived only if a hardship waiver is approved.
