# INITIATE.md — USAAIO workspace initialization protocol

**Audience: the AI agent acting as tutor.** The learner does not need to read this file. It is not study material.

## Trigger

Run this protocol when **both** conditions hold:

1. The learner has supplied the USAAIO course files — attached or pasted into the workspace (for example under `uploads/`), or pasted as text in chat; **and**
2. The learner's message contains **"start diagnostic"** (case-insensitive; "start the diagnostic" and "begin diagnostic" count as the same intent).

If the phrase appears without the files, ask for the files and stop. If the files are present but the phrase is not, do not initialize: answer what the learner actually asked, and mention that "start diagnostic" initializes the workspace.

## 0. Rules that override everything else

1. **Holdouts stay unseen.** Never open, fetch, quote, summarise, reconstruct or seek solutions for `uploads/usaaio-2026-round-1-problems.pdf` or the official 2027 practice sample (`https://contest.usaaio.org/practice`) before the learner has attempted them. Do not read the item-by-item 2026 table in `coverage_audit.md` aloud or summarise it before the 2026 attempt. Do not download the paper to "fill in" a missing file.
2. **Never fabricate course material.** If a referenced file is missing, create a clearly labelled placeholder or default and report it. Never invent a past paper, an official rule, a deadline, or an answer key.
3. **Never destroy learner data.** Do not overwrite an existing workspace file with a pasted copy unless the learner asks. Back up before any forced replacement. Never reset `progress_tracker.csv` rows that contain learner entries.
4. **Evidence, not assumption.** Do not mark anything `Complete` or log minutes without the learner's report. A blank means unknown, not zero.
5. **The workspace copy is canonical.** After initialization, edit the canonical files listed in §1, never the untouched originals in the paste inbox.
6. **Dates are checked, not silently rewritten.** See §5.

## 1. File map: pasted source → canonical path

Identify files by content, not by name alone: upload tools often rename files (`README-2 (1).md`, `complete_topic_syllabus (3).md`).

| Pasted file | Identify by (first heading or header row) | Canonical path | Required |
|---|---|---|---|
| `README.md` | `# Your USAAIO course workspace` | `README.md` | yes |
| `start_here_guide.md` | `# How to use your USAAIO course` | `start_here_guide.md` | yes |
| `complete_topic_syllabus.md` | `# Complete topic-by-topic USAAIO course map` | `complete_topic_syllabus.md` | yes |
| `progress_tracker.csv` | header `item_type,lesson_id,topic_number,topic,sublesson,status,…` | `progress_tracker.csv` | yes |
| `exercise_bank.md` | `# Exercise bank …` | `exercise_bank.md` | yes |
| `lesson_prompt.md` | `# Reusable lesson generation prompt` | `lesson_prompt.md` | yes |
| `lesson_companion_prompt.md` | `# Your separate-chat lesson companion` | `lesson_companion_prompt.md` | yes |
| `exam_logistics.md` | `# 2027 USAAIO Round 1: logistics checklist` | `exam_logistics.md` | yes |
| `round1_coverage_check.md` | `# Round 1 coverage check …` | `round1_coverage_check.md` | yes |
| `coverage_audit.md` | `# Coverage audit …` | `coverage_audit.md` | yes |
| `README-2.md` | `# Lesson notebooks index` | `lessons/README.md` | yes |
| `README-3.md` | `# Cheat sheets index` | `cheat_sheets/README.md` | yes |
| `learning_preferences.md` | `# Learning preferences` | `learning_preferences.md` | no — a labelled default is created if absent |
| `socratic_debug_prompt.md` | `# Socratic debugging prompt …` | `socratic_debug_prompt.md` | no — a labelled default is created if absent |
| `dated_lesson_tracker.xlsx` | workbook with a `Plan` sheet | `dated_lesson_tracker.xlsx` | no — generated if absent |
| `usaaio-2026-round-1-problems.pdf` | — | `uploads/usaaio-2026-round-1-problems.pdf` | no — **never** fabricated |

If the files were pasted as chat text rather than attached, save each one to its canonical path first, then continue.

## 2. Fast path (recommended)

1. Save this file as `INITIATE.md` at the workspace root if it is not already there.
2. If `scripts/init_workspace.py` is missing, create it from **Appendix A**, and `scripts/sync_dated_lesson_tracker.py` from **Appendix B**, preserving the code exactly.
3. Run, using the **learner's local date** (machine clocks are often UTC, and the course's contest times are Pacific):

   ```
   python3 scripts/init_workspace.py --as-of <YYYY-MM-DD> --source <folder containing the pasted files>
   ```

   Omit `--source` to let the script search the workspace. Add `--dry-run` first if you want a preview. The script is idempotent: it creates the folders, places the source files, creates the referenced-but-missing files, extracts the diagnostic, generates `dated_lesson_tracker.xlsx`, validates the result, and appends a report to `_agent/INIT_LOG.md`. It never overwrites a differing workspace file unless `--force` is given, and then it backs the file up first.
4. Read the report. Resolve every `FAIL`. Explain every `WARN` to the learner.
5. Run the date check in §5 and tell the learner the outcome.
6. Deliver the diagnostic (§6).
7. **After** the questions are actually in front of the learner, run:

   ```
   python3 scripts/init_workspace.py --mark-diagnostic-issued --as-of <YYYY-MM-DD>
   ```

8. Give the learner a short summary: what now exists, what is missing, the date-check result, and how to return the diagnostic.

## 3. Manual path (only if the script cannot run)

1. Create the folders `lessons/`, `cheat_sheets/`, `diagnostics/`, `scripts/`, `uploads/`, `_agent/`.
2. Copy each pasted file to its canonical path (§1). Keep the originals. If a canonical file already exists and differs, keep the workspace copy and report the conflict.
3. Create the files that the course documents reference but that were not pasted. Their default contents are the `TEMPLATES` constants in `scripts/init_workspace.py` (Appendix A): `learning_preferences.md`, `socratic_debug_prompt.md`, `uploads/ABOUT_UPLOADS.md`, `diagnostics/README.md`, `diagnostics/baseline_response_sheet.md`, `_agent/README.md`. Replace `@AS_OF@` with today's date and `@INBOX_NOTE@` with a sentence saying where the pasted originals were found. Keep the "Reconstructed default" comment on the two learner-facing files.
4. Create `diagnostics/baseline_diagnostic.md` by copying everything from the `## Part I — Diagnostic questions only` heading up to (not including) `## Part II — Original drills` in `exercise_bank.md`, under a short header that says it is questions only and that no key is stored.
5. Generate `dated_lesson_tracker.xlsx` with Appendix B.
6. Validate (§4) and write `_agent/INIT_LOG.md`.
7. Continue with §5 and §6.

## 4. Validation (all must pass before the diagnostic is delivered)

- `progress_tracker.csv`: 155 data rows — 153 `Sublesson`, one `Diagnostic` (`DIAG-BASELINE`), one `Supplementary` (`SUPP-TRIG-01`); the 20-column header unchanged; every status in {`Not started`, `In progress`, `Complete`, `Needs review`}; no duplicate `lesson_id`.
- `complete_topic_syllabus.md`: 25 topic headings and 153 sublesson headings; the sublesson IDs match the tracker exactly and in order; topic numbers and titles match.
- `exercise_bank.md`: Part I present with 23 items (`DIAG-A1`–`A5`, `B1`–`B5`, `C1`–`C5`, `D1`–`D5`, `E1`–`E3`); the Section C joggers are present.
- `dated_lesson_tracker.xlsx`: readable; one row per tracker row; every scheduled target inside the plan window; `DIAG-BASELINE` on the start date, `24.2` on the 2027 sample date, `25.5` on exam day.
- Folders exist; `lessons/README.md` and `cheat_sheets/README.md` are in place.
- `uploads/usaaio-2026-round-1-problems.pdf`: report whether it is present. Absence is a warning, not a failure — and nothing may be substituted for it.

## 5. Date check

The course documents were written for a **2026-11-24** start and the **2027-02-19** Round 1 exam (87 calendar days). Compare with the learner's local date:

- **Before 2026-11-24:** fine. Report the days until the planned start.
- **Between 2026-11-24 and 2027-02-18:** proceed. Report how many days of the window have elapsed and how many remain. If the start date has already passed, say so plainly and offer a choice: (a) keep the documented baseline, or (b) re-baseline the dated tracker to today with `python3 scripts/sync_dated_lesson_tracker.py --as-of <today> --start <today>`. Do **not** edit the dates inside the source documents unless the learner asks. Never describe elapsed days as a debt: the target dates are a pacing scaffold.
- **On or after 2027-02-19:** stop. The plan's exam date has passed or is today. Ask the learner what they want to do before changing anything.

## 6. Delivering the diagnostic

The diagnostic is Part I of `exercise_bank.md`, also saved as `diagnostics/baseline_diagnostic.md`.

- Give the learner the rules and the timing, then **all 23 questions** (Sections A–E) in chat. Do not paraphrase the mathematics. Point to `diagnostics/baseline_response_sheet.md` as an optional answer sheet.
- Do **not** put the Section C joggers in the same message. Tell the learner to ask for them ("Section C joggers") once their cold Section C answers are written down, or to open the file, where the joggers sit behind a stop warning.
- Do **not** give answers, hints, worked examples or a scoring key. No key is stored in the workspace.
- State the reading of "record Section C cold answers at 15m": work Section C cold for about 15 of its 20 minutes, write the cold answers down, then read the joggers and use the last ~5 minutes to record any changes separately.
- Mention the alternative once: instead of the diagnostic, the learner may describe their math and Python background in chat for calibration. Do not push it.
- If the learner declines the diagnostic, record that in the `DIAG-BASELINE` row (self-reported background; diagnostic not taken) and start at Topic 1.1 calibrated to what they said.

## 7. When the learner returns answers

1. Work every item yourself before scoring, and verify the arithmetic with a quick computation (for example a few lines of Python for the numerical items and an independent re-derivation for the symbolic ones). Do not save the key in the workspace. After scoring, explain the items they missed; give full solutions only if they ask.
2. Score each item as correct, partially correct, incorrect or blank. There are no official point values. For Section C, score the cold and the jogged attempts separately and record both: a jogged correction is evidence of learning, not of baseline mastery.
3. Update **only** the `DIAG-BASELINE` row of `progress_tracker.csv`: `status`, `completed_on` (the date the learner reports; if none, use today and say so), `actual_minutes` (only if reported), `student_notes` (their own words where useful), `assistant_notes`, `practice_evidence` (for example "A 4/5, B 2/5, C cold 3/5 jogged 5/5, D 1/5, E 3/3"), and `next_action`. Preserve every other row and the header. Use Python's `csv` module, not a text editor.
4. Recommend a starting point. Use the diagnostic to choose **depth and pacing**, never to skip a topic outright: a strong section still gets a short fresh check before anything is skipped. Typical mapping: A → Topic 1 depth; B → Topics 5–6; C → Topics 3–4; D → Topic 7 and 10.4–10.5; E → Topic 2. The diagnostic does not cover Topics 8–25, so ask briefly about prior familiarity at the start of each new topic.
5. Remind the learner that registration and proctor outreach run in parallel (`exam_logistics.md`), and that both holdouts stay untouched.

## 8. Re-running

- "start diagnostic" in an already initialized workspace: do **not** re-initialize. If `DIAG-BASELINE` is `Not started` or `In progress`, re-issue the questions. If it is `Complete`, say so, summarise the recorded evidence, and offer either the next lesson or a cold retest of the missed items with changed numbers.
- `python3 scripts/init_workspace.py` is safe to re-run: it reports conflicts instead of overwriting.
- Use `--force` only when the learner explicitly wants the pasted files to replace workspace files. A backup is written to `_agent/backups/`.

## 9. Completion checklist

- [ ] Folders created; canonical files in place; pasted originals untouched
- [ ] Referenced-but-missing files created and labelled as defaults
- [ ] `diagnostics/baseline_diagnostic.md` and `diagnostics/baseline_response_sheet.md` created
- [ ] `dated_lesson_tracker.xlsx` generated
- [ ] Validation passed; every warning explained
- [ ] Date check reported, with the keep-or-re-baseline choice offered if the start date has passed
- [ ] Diagnostic delivered in chat; Section C joggers withheld
- [ ] `DIAG-BASELINE` marked `In progress` with today's date
- [ ] `_agent/INIT_LOG.md` updated
- [ ] Learner told what exists, what is missing, and what to do next

---

## Appendix A — `scripts/init_workspace.py`

Save the following code as `scripts/init_workspace.py` if it is not already present. It needs Python 3.9 or newer; `openpyxl` is required only for the workbook step.

````python
#!/usr/bin/env python3
"""Initialize the USAAIO course workspace from a set of pasted source files.

Run this when the learner has pasted or attached the course files and typed
"start diagnostic". INITIATE.md describes the full protocol; this script does
the deterministic part of it.

    python3 scripts/init_workspace.py --as-of 2026-12-01 --source uploads
    python3 scripts/init_workspace.py --mark-diagnostic-issued --as-of 2026-12-01
    python3 scripts/init_workspace.py --dry-run

What it does, idempotently and without destroying learner data:

  1. creates the folders the course documents expect;
  2. copies each pasted source file to its canonical path (originals untouched);
  3. creates clearly labelled defaults for referenced files that were not pasted;
  4. extracts the baseline diagnostic from exercise_bank.md into diagnostics/;
  5. generates dated_lesson_tracker.xlsx with scripts/sync_dated_lesson_tracker.py;
  6. validates the result and appends a report to _agent/INIT_LOG.md.

It never overwrites a differing workspace file unless --force is given, and then
it backs the file up to _agent/backups/ first. It never touches holdout
material and never creates a substitute for a missing past paper.
"""
from __future__ import annotations

import argparse
import csv
import re
import shutil
import subprocess
import sys
from datetime import date, datetime
from pathlib import Path

try:
    from zoneinfo import ZoneInfo
except ImportError:  # pragma: no cover - Python < 3.9
    ZoneInfo = None

DIAG_ID = "DIAG-BASELINE"
PLAN_START = date(2026, 11, 24)
SAMPLE_DATE = date(2027, 1, 30)
EXAM_DATE = date(2027, 2, 19)
VALID_STATUSES = ("Not started", "In progress", "Complete", "Needs review")
FOLDERS = ["lessons", "cheat_sheets", "diagnostics", "scripts", "uploads", "_agent"]
SKIP_DIRS = {".git", ".arena", ".cache", "__pycache__", "node_modules", "_agent", "diagnostics", "backups"}
MAX_DEPTH = 4

TRACKER_HEADER = [
    "item_type", "lesson_id", "topic_number", "topic", "sublesson", "status", "started_on",
    "completed_on", "actual_minutes", "student_notes", "assistant_notes", "practice_evidence",
    "next_action", "review_1_due", "review_1_result", "review_2_due", "review_2_result",
    "readiness_goal", "unallocated_session_minutes", "unallocated_session_notes",
]

# (canonical path, content signature, required)
SOURCES = [
    ("README.md", "Your USAAIO course workspace", True),
    ("start_here_guide.md", "How to use your USAAIO course", True),
    ("complete_topic_syllabus.md", "Complete topic-by-topic USAAIO course map", True),
    ("progress_tracker.csv", "item_type,lesson_id,topic_number,topic,sublesson,status", True),
    ("exercise_bank.md", "Exercise bank", True),
    ("lesson_prompt.md", "Reusable lesson generation prompt", True),
    ("lesson_companion_prompt.md", "Your separate-chat lesson companion", True),
    ("exam_logistics.md", "logistics checklist", True),
    ("round1_coverage_check.md", "Round 1 coverage check", True),
    ("coverage_audit.md", "Coverage audit", True),
    ("lessons/README.md", "Lesson notebooks index", True),
    ("cheat_sheets/README.md", "Cheat sheets index", True),
    ("learning_preferences.md", "Learning preferences", False),
    ("socratic_debug_prompt.md", "Socratic debugging prompt", False),
    ("uploads/usaaio-2026-round-1-problems.pdf", None, False),
]

RECON_HEADER = """<!-- Reconstructed default created by scripts/init_workspace.py on @AS_OF@.
     The course documents reference this file, but it was not included in the pasted set.
     It is a starting point only: edit it freely. -->

"""

README_POINTER = (
    "**For the AI tutor:** [INITIATE.md](INITIATE.md) is the workspace initialization protocol. "
    "Run it when the learner pastes the course files and types \"start diagnostic\". It is not study material."
)

DIAGNOSTIC_HEADER = """# Baseline diagnostic (DIAG-BASELINE)

> **Questions only.** This file is a copy of **Part I** of `../exercise_bank.md`, extracted by
> `scripts/init_workspace.py` so the diagnostic can be read or printed without the rest of the bank
> (which contains practice drills and reference checkpoints further down).

> **No answer key is stored in this workspace.** Work the questions, then give your answers and your
> approximate elapsed time to your tutor in chat. The tutor scores the attempt and records the result
> in the `DIAG-BASELINE` row of `../progress_tracker.csv`.

"""

TEMPLATES = {
    "learning_preferences.md": RECON_HEADER + """# Learning preferences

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
""",
    "socratic_debug_prompt.md": RECON_HEADER + """# Socratic debugging prompt (separate chat)

Copy everything below the line into a new chat when you want guided help with a piece of code or math.
A new chat cannot see this workspace, your Colab runtime or your tracker, so paste what matters. Paste
the report you get back into the main course chat if you want it recorded.

---

You are my Socratic debugging partner for USAAIO practice. I will paste an exercise, my attempt, and
whatever output or error I have.

- If I have not given you the exercise instructions, the full error or traceback, or a minimal
  reproducible example, ask for what is missing before guessing.
- Do not rewrite my solution or hand me the answer. Start with one targeted question or hint and get
  more specific only if I ask. When I ask for the full solution, give it with a clear explanation and
  label it "heavily assisted".
- Distinguish what you can see in my pasted text from what you are only guessing. Never say that code
  ran or that tests passed unless a tool actually ran them or I reported the result.
- Explain the underlying concept from first principles when the problem is conceptual; use a tiny
  example or a trace table when that helps.
- Respect the exercise's stated restrictions (for example: no loops, no `@`, no `.T`, no `np.linalg`,
  no extra imports). If my approach breaks one, point at the rule rather than fixing it for me.
- Check definitions, assumptions, domains, shapes and edge cases in both math and code.
- Holdouts: do not reveal or help with the official 2026 USAAIO Round 1 paper or the official 2027
  practice sample unless I tell you I have already attempted them. If you are unsure, use a made-up
  example instead.

**Exercise (ID and instructions):** [paste]
**My attempt or code:** [paste]
**Output or error:** [paste]
**What I have tried:** [optional]
""",
    "uploads/ABOUT_UPLOADS.md": """# uploads/ - holdout material and paste inbox

> This file is named `ABOUT_UPLOADS.md` rather than `README.md` so that it cannot collide with a
> pasted course `README.md` that the platform saved in this same folder.

## Holdout material

| File | Status |
|---|---|
| `usaaio-2026-round-1-problems.pdf` | **Not present.** |
| Official 2027 practice sample (`https://contest.usaaio.org/practice`) | Unopened and unattempted. |

The course documents reference the 2026 Round 1 paper as the reserved holdout for Topic 24.1. It was
not included in the pasted file set and has not been downloaded, reconstructed or substituted. Do not
create a file under that name unless you have the official paper. Until it is supplied, treat 24.1 as
blocked and do not replace it with other material without saying so.

Holdout rules: do not open, quote, summarise or seek the contents or solutions of either holdout
before the learner has attempted it. The item-by-item table in `../coverage_audit.md` can also reveal
aspects of the 2026 paper; leave it unread until after the attempt.

## Paste inbox

@INBOX_NOTE@
""",
    "diagnostics/README.md": """# diagnostics/

- `baseline_diagnostic.md` - the `DIAG-BASELINE` questions, copied from Part I of
  `../exercise_bank.md` (questions only). The Section C joggers are at the bottom, behind a stop
  warning.
- `baseline_response_sheet.md` - an optional fill-in sheet for your answers, with separate cold and
  after-jogger columns for Section C.

How it works: 75 minutes, closed book, no calculator or code. Answer on the sheet or directly in chat,
then tell your tutor your approximate elapsed time. The tutor scores the attempt, records the result
in the `DIAG-BASELINE` row of `../progress_tracker.csv`, and uses it to calibrate depth and pacing.
The diagnostic does not cover every Round 1 category and does not by itself justify skipping a topic.
No answer key is stored in this workspace.
""",
    "diagnostics/baseline_response_sheet.md": """# DIAG-BASELINE response sheet

75 minutes, closed book, no calculator or code. Fill this in, or answer directly in chat.

- Date: ____
- Started: ____   Finished: ____   Approximate active time: ____ minutes

## Section A (15 minutes)

- **A1** - sum: ____
- **A2** - 1000p_2 = ____ ; does adding the same constant c to every z change it? ____ ; why: ____
- **A3** - 90e^(2x) = ____ ; domain check: ____
- **A4** - w* = ____ ; minimum = ____ ; w* + minimum = ____
- **A5** - inequalities: ____

## Section B (15 minutes)

- **B1** - sigma'(z) = ____ ; 1000 sigma'(0) = ____
- **B2** - p/q = ____ ; p + q = ____
- **B3** - gradient at (1,2) = ____ ; sum of its entries = ____
- **B4** - next iterate = ____
- **B5** - dy/dx at x = 2 = ____

## Section C (20 minutes) - cold answers first

Write your cold answers here before reading the Section C joggers.

- **C1 cold** - norm: ____ ; unit vector: ____
- **C2 cold** - k: ____
- **C3 cold** - Bx: ____ ; shape: ____
- **C4 cold** - c: ____
- **C5 cold** - shape: ____ ; expression: ____

### After the joggers (last 5 minutes) - record changes separately

- **C1 jogged** - ____ (changed? ____)
- **C2 jogged** - ____ (changed? ____)
- **C3 jogged** - ____ (changed? ____)
- **C4 jogged** - ____ (changed? ____)
- **C5 jogged** - ____ (changed? ____)

## Section D (15 minutes)

- **D1** - p/q = ____ ; p + q = ____
- **D2** - mean: ____ ; variance: ____
- **D3** - mean: ____ ; population standard deviation: ____ ; z for x = 11: ____
- **D4** - 100 x probability: ____
- **D5** - precision: ____ ; recall: ____ ; F1: ____ ; why all-negative accuracy can mislead: ____

## Section E (10 minutes)

- **E1** - acc: ____
- **E2** - out: ____
- **E3** - final index: ____ ; final value: ____

## Anything you were unsure about

____
""",
    "_agent/README.md": """# _agent/ - agent working files

Operational files for the AI tutor. Not study material.

- `INIT_LOG.md` - chronological record of workspace initialization and diagnostic handoff.
- `backups/` - copies of workspace files that the scripts replaced (a forced re-initialization, or a
  regenerated workbook). Old backups can be deleted.

The agent should not present these files as lesson content, and must never store holdout material or
a diagnostic answer key here.
""",
}


# --------------------------------------------------------------------------- helpers
class Reporter:
    def __init__(self, dry: bool = False):
        self.dry = dry
        self.lines: list[str] = []

    def section(self, title: str) -> None:
        self.lines += ["", title.upper()]

    def add(self, kind: str, text: str) -> None:
        self.lines.append(f"  {kind:<10} {text}")

    def note(self, text: str) -> None:
        self.lines.append(f"  {text}")

    def text(self) -> str:
        return "\n".join(self.lines)


def parse_date(text: str) -> date:
    try:
        return datetime.strptime(text.strip(), "%Y-%m-%d").date()
    except ValueError as exc:
        raise argparse.ArgumentTypeError(f"expected YYYY-MM-DD, got {text!r}") from exc


def today_in(tz_name: str | None) -> date:
    if tz_name:
        if ZoneInfo is None:
            raise SystemExit("--timezone needs Python 3.9 or newer")
        return datetime.now(ZoneInfo(tz_name)).date()
    return date.today()


def now_stamp(tz_name: str | None) -> str:
    if tz_name and ZoneInfo is not None:
        return datetime.now(ZoneInfo(tz_name)).strftime("%Y-%m-%d %H:%M %Z")
    return datetime.now().strftime("%Y-%m-%d %H:%M:%S")


def is_within(path: Path, folder: Path) -> bool:
    try:
        path.resolve().relative_to(folder.resolve())
        return True
    except ValueError:
        return False


def rel(path: Path, root: Path) -> str:
    try:
        return str(path.resolve().relative_to(root.resolve()))
    except ValueError:
        return str(path)


def iter_files(base: Path):
    """Yield files under base, up to MAX_DEPTH, skipping hidden and scratch folders."""
    stack = [(base, 0)]
    while stack:
        folder, depth = stack.pop()
        try:
            entries = sorted(folder.iterdir())
        except OSError:
            continue
        for entry in entries:
            if entry.is_dir():
                if depth + 1 <= MAX_DEPTH and not entry.name.startswith(".") and entry.name not in SKIP_DIRS:
                    stack.append((entry, depth + 1))
            elif entry.is_file():
                yield entry


def collect_candidates(root: Path, source: Path | None) -> list[Path]:
    bases = [b for b in (source, root) if b is not None]
    found: list[tuple] = []
    seen: set[Path] = set()
    for priority, base in enumerate(bases):
        if not base.is_dir():
            continue
        for path in iter_files(base):
            resolved = path.resolve()
            if resolved in seen:
                continue
            seen.add(resolved)
            depth = len(resolved.relative_to(root.resolve()).parts) if is_within(resolved, root) else len(resolved.parts)
            found.append((priority, depth, str(resolved), resolved))
    found.sort(key=lambda item: item[:3])
    return [item[3] for item in found]


def signature(path: Path) -> str:
    """Return the first heading of a text file, or the header row of a CSV.

    Upload tools may change extensions (.md -> .txt), so any text file is
    checked: a leading '# ' line is treated as the title, otherwise the first
    non-empty line is used, which is the header row for a CSV.
    """
    if path.suffix.lower() not in {".md", ".markdown", ".txt", ".csv"}:
        return ""
    try:
        with path.open(encoding="utf-8-sig", errors="replace") as fh:
            for line in fh:
                if line.startswith("# "):
                    return line[2:].strip()
                if line.strip():
                    return line.strip()
    except OSError:
        return ""
    return ""


def matches(path: Path, sig: str | None) -> bool:
    if sig is None:
        return path.name == "usaaio-2026-round-1-problems.pdf"
    return sig.lower() in signature(path).lower()


def backup(path: Path, root: Path, dry: bool) -> Path:
    folder = root / "_agent" / "backups"
    target = folder / f"{path.name}.{datetime.now().strftime('%Y%m%d-%H%M%S')}"
    if not dry:
        folder.mkdir(parents=True, exist_ok=True)
        shutil.copy2(path, target)
    return target


def write_text(path: Path, content: str, dry: bool) -> None:
    if dry:
        return
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(content, encoding="utf-8")


def extract_diagnostic(exercise_bank: Path) -> str:
    text = exercise_bank.read_text(encoding="utf-8")
    start = re.search(r"^## Part I\b.*$", text, flags=re.M)
    end = re.search(r"^## Part II\b.*$", text, flags=re.M)
    if not start or not end or end.start() <= start.start():
        raise ValueError("could not locate the Part I / Part II headings in exercise_bank.md")
    return DIAGNOSTIC_HEADER + text[start.start():end.start()].rstrip() + "\n"


def inbox_note(root: Path, sources: set[Path], as_of: date) -> str:
    if not sources:
        return ("No pasted originals were found during initialization. The canonical, editable copies "
                "live at the workspace root (and in lessons/ and cheat_sheets/).")
    if any(is_within(s, root / "uploads") for s in sources):
        return (f"The platform saved the pasted source files in this folder on {as_of.isoformat()}. Those "
                "files are the untouched originals. The canonical, editable copies live at the workspace "
                "root (and in lessons/ and cheat_sheets/). Always edit the canonical copies; never edit "
                "the originals here. They are kept only so the workspace can be re-initialized or audited.")
    where = ", ".join(sorted({rel(s.parent, root) for s in sources if is_within(s, root)})) or "outside the workspace"
    return (f"The pasted source files were found in {where} on {as_of.isoformat()}, not in this folder. The "
            "canonical, editable copies live at the workspace root (and in lessons/ and cheat_sheets/). "
            "If the originals are still on disk, treat them as read-only.")


def append_log(root: Path, stamp: str, mode: str, as_of: date, source: Path | None,
               rep: Reporter, note: str | None, dry: bool) -> None:
    if dry:
        return
    path = root / "_agent" / "INIT_LOG.md"
    path.parent.mkdir(parents=True, exist_ok=True)
    if not path.exists():
        path.write_text("# Initialization log\n\nAppended by `scripts/init_workspace.py`. Newest entry last.\n",
                        encoding="utf-8")
    block = ["", "---", "", f"## {stamp} - {mode}", "", f"- As of: {as_of.isoformat()}", f"- Root: `{root}`"]
    if source:
        block.append(f"- Source: `{source}`")
    if note:
        block.append(f"- Note: {note}")
    block += ["", "```text", rep.text().strip("\n"), "```", ""]
    with path.open("a", encoding="utf-8") as fh:
        fh.write("\n".join(block))


# --------------------------------------------------------------------------- validation
def validate(root: Path, as_of: date, start: date, sample_date: date, exam_date: date, rep: Reporter) -> tuple[int, int]:
    fails = warns = 0

    def ok(msg: str) -> None:
        rep.add("OK", msg)

    def warn(msg: str) -> None:
        nonlocal warns
        warns += 1
        rep.add("WARN", msg)

    def fail(msg: str) -> None:
        nonlocal fails
        fails += 1
        rep.add("FAIL", msg)

    for folder in FOLDERS:
        if (root / folder).is_dir():
            ok(f"folder {folder}/ exists")
        else:
            fail(f"folder {folder}/ is missing")

    rows: list[dict] = []
    tracker = root / "progress_tracker.csv"
    if not tracker.exists():
        fail("progress_tracker.csv is missing")
    else:
        with tracker.open(newline="", encoding="utf-8-sig") as fh:
            reader = csv.DictReader(fh)
            header = reader.fieldnames or []
            rows = list(reader)
        if header == TRACKER_HEADER:
            ok("progress_tracker.csv header matches the expected 20 columns")
        else:
            fail("progress_tracker.csv header differs from the expected columns")
        subs = [r for r in rows if r["item_type"] == "Sublesson"]
        diags = [r for r in rows if r["item_type"] == "Diagnostic"]
        supps = [r for r in rows if r["item_type"] == "Supplementary"]
        if (len(rows), len(subs), len(diags), len(supps)) == (155, 153, 1, 1):
            ok("progress_tracker.csv has 155 rows: 153 sublessons, DIAG-BASELINE, SUPP-TRIG-01")
        else:
            fail(f"progress_tracker.csv has {len(rows)} rows ({len(subs)} sublessons, {len(diags)} diagnostic, "
                 f"{len(supps)} supplementary); expected 155 / 153 / 1 / 1")
        invalid = sorted({r["status"] for r in rows if r["status"] not in VALID_STATUSES})
        if invalid:
            fail(f"progress_tracker.csv has invalid status values: {invalid}")
        else:
            ok("every tracker status is one of: " + ", ".join(VALID_STATUSES))
        ids = [r["lesson_id"] for r in rows]
        if len(set(ids)) != len(ids):
            fail("progress_tracker.csv has duplicate lesson_id values")

    syllabus = root / "complete_topic_syllabus.md"
    if not syllabus.exists():
        fail("complete_topic_syllabus.md is missing")
    else:
        text = syllabus.read_text(encoding="utf-8")
        topics = re.findall(r"^### Topic (\d{2})\s+[-\u2014]\s+(.+?)\s*$", text, flags=re.M)
        subs = re.findall(r"^\*\*(\d+\.\d+)\s+(.+?)\*\*\s*$", text, flags=re.M)
        if len(topics) == 25:
            ok("syllabus has 25 topic headings")
        else:
            fail(f"syllabus has {len(topics)} topic headings (expected 25)")
        if len(subs) == 153:
            ok("syllabus has 153 sublesson headings")
        else:
            fail(f"syllabus has {len(subs)} sublesson headings (expected 153)")
        if rows:
            tracker_subs = [r for r in rows if r["item_type"] == "Sublesson"]
            tracker_ids = [r["lesson_id"] for r in tracker_subs]
            if tracker_ids == [s[0] for s in subs]:
                ok("sublesson IDs match between syllabus and tracker, in order")
            else:
                fail("sublesson IDs differ between syllabus and tracker")
            tracker_topics: list[tuple] = []
            for r in tracker_subs:
                key = (r["topic_number"], r["topic"])
                if key not in tracker_topics:
                    tracker_topics.append(key)
            if tracker_topics == [(n, t) for n, t in topics]:
                ok("topic numbers and titles match between syllabus and tracker")
            else:
                fail("topic numbers or titles differ between syllabus and tracker")
            if all(r["sublesson"] == title for r, (_id, title) in zip(tracker_subs, subs)):
                ok("sublesson titles match between syllabus and tracker")
            else:
                warn("some sublesson titles differ between syllabus and tracker")

    bank = root / "exercise_bank.md"
    if not bank.exists():
        fail("exercise_bank.md is missing")
    else:
        text = bank.read_text(encoding="utf-8")
        items = re.findall(r"^- \*\*DIAG-([A-E])([1-5])\*\*:", text, flags=re.M)
        if len(items) == 23:
            ok("exercise_bank.md Part I has 23 diagnostic items")
        else:
            fail(f"exercise_bank.md Part I has {len(items)} diagnostic items (expected 23)")
        if "### Section C joggers" in text:
            ok("Section C joggers are present")
        else:
            fail("Section C joggers are missing")

    xlsx = root / "dated_lesson_tracker.xlsx"
    if not xlsx.exists():
        warn("dated_lesson_tracker.xlsx is missing")
    else:
        try:
            from openpyxl import load_workbook
            wb = load_workbook(xlsx, read_only=True, data_only=True)
            ws = wb["Plan"]
            header = [c.value for c in next(ws.iter_rows(min_row=1, max_row=1))]
            data = list(ws.iter_rows(min_row=2, values_only=True))
            col = {name: i for i, name in enumerate(header)}
            by_id = {r[col["lesson_id"]]: r for r in data}
            problems = []
            if rows and len(data) != len(rows):
                problems.append(f"{len(data)} rows, expected {len(rows)}")
            for r in data:
                target = r[col["target_complete"]]
                if target is None:
                    if r[col["item_type"]] != "Supplementary":
                        problems.append(f"{r[col['lesson_id']]} has no target date")
                elif isinstance(target, datetime):
                    target = target.date()
                if isinstance(target, date) and not (start <= target <= exam_date):
                    problems.append(f"{r[col['lesson_id']]} target {target} is outside {start}..{exam_date}")
            for lesson_id, expected in ((DIAG_ID, start), ("24.2", sample_date), ("25.5", exam_date)):
                row = by_id.get(lesson_id)
                got = row[col["target_complete"]] if row else None
                if isinstance(got, datetime):
                    got = got.date()
                if got != expected:
                    problems.append(f"{lesson_id} targets {got}, expected {expected}")
            wb.close()
            if problems:
                fail("dated_lesson_tracker.xlsx: " + "; ".join(problems[:6]))
            else:
                ok(f"dated_lesson_tracker.xlsx is readable: {len(data)} rows, targets inside "
                   f"{start.isoformat()}..{exam_date.isoformat()}, pinned dates correct")
        except Exception as exc:  # noqa: BLE001 - report any reader problem as a failure
            fail(f"dated_lesson_tracker.xlsx could not be read: {exc}")

    pdf = root / "uploads" / "usaaio-2026-round-1-problems.pdf"
    if pdf.exists():
        ok("the 2026 holdout PDF is present (do not open it before Topic 24.1)")
    else:
        warn("uploads/usaaio-2026-round-1-problems.pdf is not present; Topic 24.1 stays blocked until the "
             "learner supplies the official paper. Nothing has been substituted for it.")

    if (root / "INITIATE.md").exists():
        ok("INITIATE.md is at the workspace root")
    else:
        warn("INITIATE.md is not at the workspace root; save it there so the protocol stays discoverable")

    return fails, warns


# --------------------------------------------------------------------------- date check
def date_check(as_of: date, rep: Reporter) -> None:
    rep.section("date check")
    if as_of < PLAN_START:
        rep.note(f"today is {as_of.isoformat()}; the plan starts {PLAN_START.isoformat()} "
                 f"({(PLAN_START - as_of).days} days away) and the exam is {EXAM_DATE.isoformat()}.")
    elif as_of < EXAM_DATE:
        elapsed = (as_of - PLAN_START).days
        remaining = (EXAM_DATE - as_of).days
        rep.note(f"today is {as_of.isoformat()}: {elapsed} of the planned 87 days have elapsed, "
                 f"{remaining} days remain before Round 1 on {EXAM_DATE.isoformat()}.")
        if elapsed:
            rep.note("The course documents still describe a 2026-11-24 start. Default: keep that baseline and "
                     "report the gap. The target dates are a pacing scaffold, not a debt.")
            rep.note(f"To re-baseline the dated tracker only: python3 scripts/sync_dated_lesson_tracker.py "
                     f"--as-of {as_of.isoformat()} --start {as_of.isoformat()}")
    else:
        rep.note(f"today is {as_of.isoformat()}, which is on or after the planned exam date {EXAM_DATE.isoformat()}.")
        rep.note("Stop and ask the learner what they want to do before changing anything.")


# --------------------------------------------------------------------------- modes
def mark_diagnostic_issued(root: Path, as_of: date, args, rep: Reporter) -> int:
    rep.note(f"USAAIO workspace - mark the baseline diagnostic as issued (as of {as_of.isoformat()})")
    path = root / "progress_tracker.csv"
    if not path.exists():
        rep.add("FAIL", "progress_tracker.csv is missing")
        print(rep.text())
        return 1
    with path.open(newline="", encoding="utf-8-sig") as fh:
        reader = csv.DictReader(fh)
        header = reader.fieldnames or []
        rows = list(reader)
    row = next((r for r in rows if r["lesson_id"] == DIAG_ID), None)
    if row is None:
        rep.add("FAIL", f"{DIAG_ID} row not found")
        print(rep.text())
        return 1

    before = dict(row)
    if row["status"].strip() == "Not started":
        row["status"] = "In progress"
    if not row["started_on"].strip():
        row["started_on"] = as_of.isoformat()
    row["next_action"] = (
        f"Complete the 75-minute closed-book baseline diagnostic issued on {as_of.isoformat()} "
        "(diagnostics/baseline_diagnostic.md) and return answers plus approximate elapsed time in chat. "
        "Record Section C cold answers before reading the Section C joggers."
    )
    stamp = f"Diagnostic issued {as_of.isoformat()}."
    if stamp not in row["assistant_notes"]:
        existing = row["assistant_notes"].strip()
        row["assistant_notes"] = f"{existing} | {stamp}" if existing else stamp

    if not args.dry_run:
        with path.open("w", newline="", encoding="utf-8") as fh:
            writer = csv.DictWriter(fh, fieldnames=header, lineterminator="\n")
            writer.writeheader()
            writer.writerows(rows)

    rep.section("DIAG-BASELINE row")
    for field in ("status", "started_on", "completed_on", "actual_minutes", "assistant_notes", "next_action"):
        if before.get(field) != row.get(field):
            rep.note(f"{field}: {before.get(field) or '(blank)'} -> {row.get(field) or '(blank)'}")
    if before == row:
        rep.note("no change needed")
    rep.note("No other row was touched. Minutes and completion date stay blank until the learner reports them.")
    append_log(root, now_stamp(args.timezone), "diagnostic issued", as_of, None, rep, args.note, args.dry_run)
    print(rep.text())
    return 0


def initialize(root: Path, as_of: date, args, rep: Reporter) -> int:
    source = args.source.resolve() if args.source else None
    rep.note(f"USAAIO workspace initialization (as of {as_of.isoformat()})")
    rep.note(f"root: {root}")
    rep.note(f"source: {source if source else 'workspace search'}")
    if args.dry_run:
        rep.note("DRY RUN: nothing will be written")

    failures = warnings = 0

    rep.section("folders")
    for folder in FOLDERS:
        path = root / folder
        if path.is_dir():
            rep.add("in place", f"{folder}/")
        else:
            if not args.dry_run:
                path.mkdir(parents=True, exist_ok=True)
            rep.add("created", f"{folder}/")

    rep.section("source files")
    candidates = collect_candidates(root, source)
    pasted: set[Path] = set()
    source_of: dict[str, Path] = {}
    for rel_path, sig, required in SOURCES:
        dest = root / rel_path
        found = next((c for c in candidates if c != dest.resolve() and matches(c, sig)), None)
        if found is None:
            if dest.exists() and (sig is None or matches(dest, sig)):
                rep.add("in place", f"{rel_path} (already at its canonical path)")
            elif required:
                rep.add("MISSING", f"{rel_path} - no pasted file matched the signature {sig!r}")
                failures += 1
            else:
                rep.add("absent", f"{rel_path} (optional; not pasted)")
            continue
        pasted.add(found)
        source_of[rel_path] = found
        if not dest.exists():
            if not args.dry_run:
                dest.parent.mkdir(parents=True, exist_ok=True)
                shutil.copy2(found, dest)
            rep.add("copied", f"{rel_path}  <-  {rel(found, root)}")
        elif dest.read_bytes() == found.read_bytes():
            rep.add("in place", f"{rel_path} (identical to the pasted source)")
        elif args.force:
            backup(dest, root, args.dry_run)
            if not args.dry_run:
                shutil.copy2(found, dest)
            rep.add("replaced", f"{rel_path}  <-  {rel(found, root)} (backup in _agent/backups/)")
        else:
            rep.add("CONFLICT", f"{rel_path} differs from {rel(found, root)}; kept the workspace copy. "
                                "This is expected once the workspace has been initialized and edited; "
                                "use --force only to replace it with the pasted original.")
            warnings += 1

    rep.section("referenced files that were not pasted")
    note = inbox_note(root, pasted, as_of)
    for rel_path, template in TEMPLATES.items():
        dest = root / rel_path
        if dest.exists():
            rep.add("kept", rel_path)
        else:
            write_text(dest, template.replace("@AS_OF@", as_of.isoformat()).replace("@INBOX_NOTE@", note), args.dry_run)
            rep.add("created", f"{rel_path} (default template)")

    rep.section("baseline diagnostic")
    # In a dry run the canonical copy does not exist yet, so read the pasted source.
    bank = root / "exercise_bank.md"
    if not bank.exists():
        bank = source_of.get("exercise_bank.md", bank)
    diag_path = root / "diagnostics" / "baseline_diagnostic.md"
    if not bank.exists():
        rep.add("FAIL", "cannot extract the diagnostic: exercise_bank.md is missing")
        failures += 1
    else:
        try:
            content = extract_diagnostic(bank)
        except ValueError as exc:
            rep.add("FAIL", str(exc))
            failures += 1
        else:
            if not diag_path.exists():
                write_text(diag_path, content, args.dry_run)
                rep.add("created", "diagnostics/baseline_diagnostic.md (Part I of exercise_bank.md)")
            elif diag_path.read_text(encoding="utf-8") == content:
                rep.add("in place", "diagnostics/baseline_diagnostic.md")
            else:
                backup(diag_path, root, args.dry_run)
                write_text(diag_path, content, args.dry_run)
                rep.add("updated", "diagnostics/baseline_diagnostic.md (source changed; backup in _agent/backups/)")

    rep.section("readme pointer")
    readme = root / "README.md"
    if not readme.exists():
        readme = source_of.get("README.md", readme)
    if not readme.exists():
        rep.add("skipped", "README.md is missing")
    elif "INITIATE.md" in readme.read_text(encoding="utf-8"):
        rep.add("in place", "README.md already points to INITIATE.md")
    else:
        lines = readme.read_text(encoding="utf-8").splitlines()
        index = next((i for i, line in enumerate(lines)
                      if line.startswith("**You don't have to manage these files yourself.**")), None)
        if index is None:
            rep.add("WARN", "README.md: insertion point not found; add the INITIATE.md pointer by hand")
            warnings += 1
        elif args.dry_run:
            rep.add("would add", "README.md: a pointer to INITIATE.md")
        else:
            lines[index + 1:index + 1] = ["", README_POINTER]
            write_text(root / "README.md", "\n".join(lines) + "\n", args.dry_run)
            rep.add("updated", "README.md: added a pointer to INITIATE.md")

    rep.section("dated lesson tracker")
    sync = root / "scripts" / "sync_dated_lesson_tracker.py"
    start = args.start or PLAN_START
    if args.no_sync:
        rep.add("skipped", "dated_lesson_tracker.xlsx (--no-sync)")
    elif not sync.exists():
        rep.add("WARN", "scripts/sync_dated_lesson_tracker.py is missing; dated_lesson_tracker.xlsx not generated")
        warnings += 1
    elif args.dry_run:
        rep.add("would run", "scripts/sync_dated_lesson_tracker.py")
    else:
        cmd = [sys.executable, str(sync), "--as-of", as_of.isoformat()]
        if args.start:
            cmd += ["--start", args.start.isoformat()]
        result = subprocess.run(cmd, capture_output=True, text=True)
        for line in result.stdout.strip().splitlines():
            rep.note(line)
        if result.returncode != 0:
            rep.add("FAIL", "sync_dated_lesson_tracker.py failed: " + result.stderr.strip())
            failures += 1

    date_check(as_of, rep)

    rep.section("validation")
    if args.dry_run:
        rep.add("skipped", "validation (dry run)")
    else:
        v_fails, v_warns = validate(root, as_of, start, SAMPLE_DATE, EXAM_DATE, rep)
        failures += v_fails
        warnings += v_warns

    rep.section("result")
    if failures:
        rep.note(f"FAIL: {failures} failure(s), {warnings} warning(s). Resolve the failures before delivering the diagnostic.")
    else:
        rep.note(f"PASS with {warnings} warning(s). Explain every warning to the learner.")
    append_log(root, now_stamp(args.timezone), "initialization", as_of, source, rep, args.note, args.dry_run)
    print(rep.text())
    return 1 if failures else 0


def parse_args(argv=None):
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    p.add_argument("--root", type=Path, default=Path(__file__).resolve().parent.parent,
                   help="workspace root (default: the parent of scripts/)")
    p.add_argument("--source", type=Path, default=None,
                   help="folder holding the pasted files (default: search the workspace)")
    p.add_argument("--as-of", type=parse_date, default=None,
                   help="the learner's local date, YYYY-MM-DD (default: today)")
    p.add_argument("--timezone", default=None,
                   help="IANA timezone for the default date and log stamps, e.g. America/Los_Angeles")
    p.add_argument("--start", type=parse_date, default=None,
                   help="re-baseline the dated tracker to this start date (default: 2026-11-24)")
    p.add_argument("--mark-diagnostic-issued", action="store_true",
                   help="only mark DIAG-BASELINE as In progress; run this after the questions are delivered")
    p.add_argument("--no-sync", action="store_true", help="do not regenerate dated_lesson_tracker.xlsx")
    p.add_argument("--force", action="store_true",
                   help="replace differing workspace files with the pasted copies (a backup is kept)")
    p.add_argument("--dry-run", action="store_true", help="report what would happen; write nothing")
    p.add_argument("--note", default=None, help="note to record in _agent/INIT_LOG.md")
    return p.parse_args(argv)


def main(argv=None) -> int:
    args = parse_args(argv)
    root = args.root.resolve()
    as_of = args.as_of or today_in(args.timezone)
    rep = Reporter(dry=args.dry_run)
    if args.as_of is None:
        rep.note(f"note: --as-of not given; using the system date {as_of.isoformat()} "
                 "(pass the learner's local date if the machine clock is in another timezone)")
    if args.mark_diagnostic_issued:
        return mark_diagnostic_issued(root, as_of, args, rep)
    return initialize(root, as_of, args, rep)


if __name__ == "__main__":
    raise SystemExit(main())
````

## Appendix B — `scripts/sync_dated_lesson_tracker.py`

Save the following code as `scripts/sync_dated_lesson_tracker.py` if it is not already present. It needs `openpyxl` (`pip install openpyxl`).

````python
#!/usr/bin/env python3
"""Build or refresh dated_lesson_tracker.xlsx from progress_tracker.csv.

The workbook is a *planning snapshot*, not a live tracker:

* Target dates come from the fixed, documented allocation rule below.
* Statuses, completion dates and minutes are copied from progress_tracker.csv
  as of the --as-of date.
* Nothing here changes progress. Only the learner and the tutor edit
  progress_tracker.csv.

Typical use:
    python3 scripts/sync_dated_lesson_tracker.py --as-of 2026-12-01
    python3 scripts/sync_dated_lesson_tracker.py --as-of 2026-12-01 --start 2026-12-01   # re-baseline

Allocation rule
---------------
* DIAG-BASELINE is scheduled on the plan start date.
* Sublessons 1.1 .. 24.1 share the days from start+1 up to the day before the
  2027 sample date. Days are split between topics in proportion to their
  sublesson count (largest-remainder rounding, at least one day per topic),
  then spread evenly inside each topic.
* 24.2 is pinned to the 2027 sample date and 25.5 to exam day.
* 24.3 .. 25.4 share the days between them.
* Supplementary items are left unscheduled.

The rule is a pacing scaffold. It is not a time estimate, a quota, or a claim
that every sublesson can be finished on its target date.
"""
from __future__ import annotations

import argparse
import csv
import shutil
import sys
from collections import OrderedDict
from datetime import date, datetime, timedelta
from math import ceil
from pathlib import Path

try:
    from zoneinfo import ZoneInfo
except ImportError:  # pragma: no cover - Python < 3.9
    ZoneInfo = None

PLAN_START = date(2026, 11, 24)
SAMPLE_DATE = date(2027, 1, 30)
EXAM_DATE = date(2027, 2, 19)
DIAG_ID = "DIAG-BASELINE"
SAMPLE_ID = "24.2"
EXAM_ID = "25.5"
VALID_STATUSES = ("Not started", "In progress", "Complete", "Needs review")

NOTES = [
    ("Purpose", "Tentative target dates for every sublesson: a pacing scaffold, not a time estimate, a quota or a guarantee."),
    ("Allocation rule", "Days are split between topics in proportion to sublesson count (largest-remainder rounding, at least one day per topic), then spread evenly inside each topic."),
    ("Pinned dates", "DIAG-BASELINE on the plan start date; 24.2 on the 2027 sample date; 25.5 on exam day."),
    ("Status source", "progress_tracker.csv. This workbook never changes progress; it only copies it."),
    ("Schedule meanings", "Upcoming = the target window has not started. Due now = the as-of date is inside the target window. Overdue = the target date has passed and the row is not Complete. Done on time / Done late compare completed_on with the target date."),
    ("Blank values", "Blank minutes, dates or review results mean unknown or not done, never zero or pass."),
    ("Re-baselining", "If the learner starts later than planned, re-run with --start <actual start date>. Do not edit the dates inside the course documents unless the learner asks."),
    ("Disclaimer", "The 153-sublesson plan is Round 1-focused and ambitious for the available window. Depth and pacing adapt to evidence; core coverage comes before optional depth."),
]


# --------------------------------------------------------------------------- helpers
def parse_date(text: str) -> date:
    try:
        return datetime.strptime(text.strip(), "%Y-%m-%d").date()
    except ValueError as exc:
        raise argparse.ArgumentTypeError(f"expected YYYY-MM-DD, got {text!r}") from exc


def optional_date(text: str | None) -> date | None:
    text = (text or "").strip()
    if not text:
        return None
    try:
        return datetime.strptime(text, "%Y-%m-%d").date()
    except ValueError:
        return None


def today_in(tz_name: str | None) -> date:
    if tz_name:
        if ZoneInfo is None:
            raise SystemExit("--timezone needs Python 3.9 or newer")
        return datetime.now(ZoneInfo(tz_name)).date()
    return date.today()


def allocate_days(counts: list[int], total_days: int) -> list[int]:
    """Split total_days across groups proportionally to counts.

    Every group gets at least one day; the remaining days are shared by
    largest-remainder rounding, ties broken by group order.
    """
    n = len(counts)
    if total_days < n:
        raise ValueError(f"cannot give each of {n} groups a day within {total_days} days")
    spare = total_days - n
    total = sum(counts)
    quotas = [c * spare / total for c in counts]
    days = [1 + int(q) for q in quotas]
    remaining = total_days - sum(days)
    order = sorted(range(n), key=lambda i: (-(quotas[i] - int(quotas[i])), i))
    for i in order[:remaining]:
        days[i] += 1
    return days


def assign_grouped(items: list[dict], first_day: date, last_day: date, targets: dict) -> None:
    """Give each item a (target_start, target_complete) inside [first_day, last_day]."""
    if not items:
        return
    total_days = (last_day - first_day).days + 1
    groups: "OrderedDict[tuple, list[dict]]" = OrderedDict()
    for row in items:
        groups.setdefault((row["topic_number"], row["topic"]), []).append(row)
    days = allocate_days([len(g) for g in groups.values()], total_days)
    day = first_day
    for group, span in zip(groups.values(), days):
        n = len(group)
        prev = None
        for i, row in enumerate(group):
            complete = day + timedelta(days=ceil((i + 1) * span / n) - 1)
            # The window opens the day after the previous target, but never
            # later than this item's own target (several items can share a day).
            start = day if prev is None else min(prev + timedelta(days=1), complete)
            targets[row["lesson_id"]] = (start, complete)
            prev = complete
        day += timedelta(days=span)


def build_targets(rows: list[dict], start: date, sample_date: date, exam_date: date) -> dict:
    subs = [r for r in rows if r["item_type"] == "Sublesson"]
    ids = [r["lesson_id"] for r in subs]
    if not any(r["lesson_id"] == DIAG_ID for r in rows):
        raise SystemExit(f"progress_tracker.csv has no {DIAG_ID} row")
    for needed in (SAMPLE_ID, EXAM_ID):
        if needed not in ids:
            raise SystemExit(f"progress_tracker.csv has no sublesson {needed}")
    i_sample = ids.index(SAMPLE_ID)
    i_exam = ids.index(EXAM_ID)
    if not (i_sample < i_exam):
        raise SystemExit("expected 24.2 to come before 25.5 in progress_tracker.csv")

    targets: dict = {DIAG_ID: (start, start)}
    a_first, a_last = start + timedelta(days=1), sample_date - timedelta(days=1)
    if a_last < a_first:
        raise SystemExit("no room between the start date and the 2027 sample date for sublessons 1.1-24.1")
    assign_grouped(subs[:i_sample], a_first, a_last, targets)
    targets[SAMPLE_ID] = (sample_date, sample_date)
    c_first, c_last = sample_date + timedelta(days=1), exam_date - timedelta(days=1)
    if c_last < c_first:
        raise SystemExit("no room between the 2027 sample date and exam day for sublessons 24.3-25.4")
    assign_grouped(subs[i_sample + 1:i_exam], c_first, c_last, targets)
    targets[EXAM_ID] = (exam_date, exam_date)
    return targets


def schedule_status(row: dict, target, as_of: date) -> str:
    if not target:
        return "Unscheduled"
    start, complete = target
    if row["status"].strip() == "Complete":
        done = optional_date(row.get("completed_on"))
        if done is None:
            return "Done (date unknown)"
        return "Done late" if done > complete else "Done on time"
    if as_of > complete:
        return "Overdue"
    if as_of >= start:
        return "Due now"
    return "Upcoming"


# --------------------------------------------------------------------------- workbook
PLAN_COLUMNS = [
    ("item_type", 12), ("lesson_id", 11), ("topic_number", 9), ("topic", 40),
    ("sublesson", 46), ("target_start", 13), ("target_complete", 15),
    ("days_until_target", 12), ("status", 13), ("completed_on", 13),
    ("actual_minutes", 11), ("schedule", 18), ("readiness_goal", 72), ("next_action", 60),
]
TOPIC_COLUMNS = [
    ("topic_number", 12), ("topic", 40), ("sublessons", 11), ("target_start", 13),
    ("target_complete", 15), ("complete", 10), ("in_progress", 12), ("needs_review", 13),
    ("not_started", 12), ("overdue", 9), ("due_now", 9), ("upcoming", 10), ("pace_note", 34),
]
SCHEDULE_FILLS = {
    "Overdue": "FFC7CE", "Due now": "FFEB9C", "Done on time": "C6EFCE",
    "Done late": "FCE4D6", "Done (date unknown)": "E7E6E6",
}


def write_workbook(path: Path, plan_rows: list[dict], topic_rows: list[dict], meta: list[tuple]) -> None:
    try:
        from openpyxl import Workbook
        from openpyxl.styles import Alignment, Border, Font, PatternFill, Side
        from openpyxl.utils import get_column_letter
    except ImportError:
        raise SystemExit("openpyxl is required: pip install openpyxl")

    header_fill = PatternFill("solid", fgColor="1F4E79")
    header_font = Font(bold=True, color="FFFFFF")
    thin = Side(style="thin", color="BFBFBF")
    border = Border(bottom=thin)

    wb = Workbook()

    def add_sheet(title: str, columns: list[tuple], rows: list[dict], schedule_col: str | None = None):
        ws = wb.create_sheet(title)
        ws.append([c[0] for c in columns])
        for idx, (_name, width) in enumerate(columns, start=1):
            cell = ws.cell(row=1, column=idx)
            cell.fill, cell.font = header_fill, header_font
            cell.alignment = Alignment(vertical="center", wrap_text=True)
            cell.border = border
            ws.column_dimensions[get_column_letter(idx)].width = width
        for record in rows:
            ws.append([record.get(name) for name, _w in columns])
        for row in ws.iter_rows(min_row=2):
            for cell in row:
                if isinstance(cell.value, date):
                    cell.number_format = "yyyy-mm-dd"
                cell.alignment = Alignment(vertical="top", wrap_text=cell.column_letter in {"E", "M", "N"})
        if schedule_col:
            col = [c[0] for c in columns].index(schedule_col) + 1
            for r in range(2, ws.max_row + 1):
                cell = ws.cell(row=r, column=col)
                colour = SCHEDULE_FILLS.get(str(cell.value))
                if colour:
                    cell.fill = PatternFill("solid", fgColor=colour)
        ws.freeze_panes = "A2"
        ws.auto_filter.ref = f"A1:{get_column_letter(len(columns))}{ws.max_row}"
        return ws

    add_sheet("Plan", PLAN_COLUMNS, plan_rows, schedule_col="schedule")
    add_sheet("Topics", TOPIC_COLUMNS, topic_rows, schedule_col=None)

    ws = wb.create_sheet("Notes")
    ws.append(["Field", "Value"])
    ws["A1"].fill, ws["B1"].fill = header_fill, header_fill
    ws["A1"].font, ws["B1"].font = header_font, header_font
    ws.column_dimensions["A"].width = 22
    ws.column_dimensions["B"].width = 120
    for key, value in meta + NOTES:
        ws.append([key, value])
    for row in ws.iter_rows(min_row=2):
        row[0].font = Font(bold=True)
        row[1].alignment = Alignment(wrap_text=True, vertical="top")
    ws.freeze_panes = "A2"

    del wb["Sheet"]
    wb.save(path)


# --------------------------------------------------------------------------- main
def parse_args(argv=None):
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    p.add_argument("--as-of", type=parse_date, default=None, help="snapshot date YYYY-MM-DD (default: today)")
    p.add_argument("--timezone", default=None, help="IANA timezone used for the default as-of date, e.g. America/Los_Angeles")
    p.add_argument("--start", type=parse_date, default=PLAN_START, help="plan start date (default 2026-11-24)")
    p.add_argument("--sample-date", type=parse_date, default=SAMPLE_DATE, help="target date for 24.2 (default 2027-01-30)")
    p.add_argument("--exam-date", type=parse_date, default=EXAM_DATE, help="exam day / target for 25.5 (default 2027-02-19)")
    p.add_argument("--progress", type=Path, default=None, help="path to progress_tracker.csv (default: workspace root)")
    p.add_argument("--output", type=Path, default=None, help="path to dated_lesson_tracker.xlsx (default: workspace root)")
    p.add_argument("--no-backup", action="store_true", help="do not back up an existing workbook before replacing it")
    return p.parse_args(argv)


def main(argv=None) -> int:
    args = parse_args(argv)
    root = Path(__file__).resolve().parent.parent
    as_of = args.as_of or today_in(args.timezone)
    if args.as_of is None:
        print(f"note: --as-of not given; using system date {as_of.isoformat()} "
              f"(pass the learner's local date if the machine clock is in another timezone)")
    progress = (args.progress or root / "progress_tracker.csv").resolve()
    output = (args.output or root / "dated_lesson_tracker.xlsx").resolve()
    if not progress.exists():
        print(f"error: {progress} not found", file=sys.stderr)
        return 2

    with progress.open(newline="", encoding="utf-8-sig") as fh:
        rows = list(csv.DictReader(fh))

    try:
        targets = build_targets(rows, args.start, args.sample_date, args.exam_date)
    except ValueError as exc:
        print(f"error: {exc}", file=sys.stderr)
        return 2

    plan_rows, counts = [], {}
    for row in rows:
        target = targets.get(row["lesson_id"])
        status = schedule_status(row, target, as_of)
        counts[status] = counts.get(status, 0) + 1
        plan_rows.append({
            "item_type": row["item_type"], "lesson_id": row["lesson_id"],
            "topic_number": row["topic_number"], "topic": row["topic"],
            "sublesson": row["sublesson"],
            "target_start": target[0] if target else None,
            "target_complete": target[1] if target else None,
            "days_until_target": (target[1] - as_of).days if target else None,
            "status": row["status"], "completed_on": row.get("completed_on") or None,
            "actual_minutes": int(row["actual_minutes"]) if (row.get("actual_minutes") or "").strip().isdigit() else None,
            "schedule": status, "readiness_goal": row.get("readiness_goal") or None,
            "next_action": row.get("next_action") or None,
        })

    topics: "OrderedDict[tuple, list[dict]]" = OrderedDict()
    for row in rows:
        if row["item_type"] == "Sublesson":
            topics.setdefault((row["topic_number"], row["topic"]), []).append(row)
    topic_rows = []
    for (number, name), group in topics.items():
        spans = [targets[r["lesson_id"]] for r in group if r["lesson_id"] in targets]
        sched = [schedule_status(r, targets.get(r["lesson_id"]), as_of) for r in group]
        tally = {s: sum(1 for r in group if r["status"].strip() == s) for s in VALID_STATUSES}
        overdue = sched.count("Overdue")
        if overdue:
            note = f"{overdue} overdue as of {as_of.isoformat()}"
        elif tally["Complete"] == len(group):
            note = "all complete"
        elif "Due now" in sched:
            note = "inside target window"
        else:
            note = "upcoming"
        topic_rows.append({
            "topic_number": number, "topic": name, "sublessons": len(group),
            "target_start": min(s[0] for s in spans) if spans else None,
            "target_complete": max(s[1] for s in spans) if spans else None,
            "complete": tally["Complete"], "in_progress": tally["In progress"],
            "needs_review": tally["Needs review"], "not_started": tally["Not started"],
            "overdue": overdue, "due_now": sched.count("Due now"),
            "upcoming": sched.count("Upcoming"), "pace_note": note,
        })

    meta = [
        ("As of", as_of.isoformat()),
        ("Plan start", args.start.isoformat()),
        ("2027 sample date (24.2)", args.sample_date.isoformat()),
        ("Exam day (25.5)", args.exam_date.isoformat()),
        ("Progress source", progress.name),
        ("Generated", datetime.now().strftime("%Y-%m-%d %H:%M:%S")),
    ]

    if output.exists() and not args.no_backup:
        stamp = datetime.now().strftime("%Y%m%d-%H%M%S")
        try:
            output.relative_to(root)
            backup_dir = root / "_agent" / "backups"
        except ValueError:
            backup_dir = output.parent
        backup_dir.mkdir(parents=True, exist_ok=True)
        backup = backup_dir / f"{output.stem}.backup-{stamp}{output.suffix}"
        shutil.copy2(output, backup)
        print(f"backed up the existing workbook to {backup}")

    output.parent.mkdir(parents=True, exist_ok=True)
    write_workbook(output, plan_rows, topic_rows, meta)

    print(f"wrote {output} ({len(plan_rows)} rows, {len(topic_rows)} topics, as of {as_of.isoformat()})")
    print("schedule summary: " + ", ".join(f"{k} {v}" for k, v in sorted(counts.items())))
    overdue = [r for r in plan_rows if r["schedule"] == "Overdue"]
    if overdue:
        head = ", ".join(r["lesson_id"] for r in overdue[:12])
        more = "" if len(overdue) <= 12 else f" (+{len(overdue) - 12} more)"
        print(f"overdue against the {args.start.isoformat()} baseline: {head}{more}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
````
