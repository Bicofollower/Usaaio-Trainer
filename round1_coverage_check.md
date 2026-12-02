# Round 1 coverage check — no holdout item details

## Bottom line

The 153-sublesson roadmap is a **substantive starting plan for the published 2027 Round 1 categories**, not proof of complete coverage, mastery, a qualifying score, or a guarantee that every lesson can be finished before the exam. The number 153 is an organizational count, not a target or a score. Lessons are written, taught and practiced as the learner progresses. Change, deepen or add material when evidence shows a gap.

This review used the official Round 1 topic list, the general syllabus, and the course roadmap (`complete_topic_syllabus.md`). It did **not** reopen the 2026 paper or inspect the 2027 sample. The other file `coverage_audit.md` contains item-by-item 2026 skill and restriction descriptions: those can reveal aspects of the holdout even without numbers or solutions. Avoid that section until after attempting the paper.

## Official Round 1 categories and planned course locations

| Published category | Planned coverage | What still has to be demonstrated |
|---|---|---|
| Markdown in Colab | 2.1, 22.6 | Independently write and render a clear explanation, equations and code snippets. |
| Math foundations | 1, 3–7, 14–15 | Build from first principles; independently apply linear algebra, probability, multivariable derivatives, optimization and assumptions. **Basic duality 6.7 and Hoeffding 15.3 are named-syllabus priorities**, though advanced proofs can wait if necessary. |
| Basic coding | 2, 8–9, 12–13 | Use Python, NumPy, pandas, matplotlib, seaborn and scikit-learn on small fresh tasks, not just recognize syntax. |
| Machine learning | 10–15 | Explain and apply the explicitly named model families, data splits and validation, loss functions, k-means and PCA; include a train/transform PCA implementation where appropriate. |
| PyTorch coding | 16, 18, 20, 22 | Write, test and debug CPU tensors, modules, training and inference, including file/state handling. |
| Deep learning foundations | 17–18 | Trace forward passes and backprop by hand, and understand affine layers, batch normalization and dropout. |
| CNN basics | 19–20 | Explain convolutions and pooling, compute shapes/parameters and test small models. |

These are mappings to planned descriptions, not completed lesson audits. The organizer's categories and examples are broad; the 2027 sample has not been inspected, so the map cannot guarantee every question type or depth.

The general syllabus covers additional topics including transformers, NLP and generative models. The Round 1 page lists seven selected headings, not every heading of the broader syllabus. The 153-sublesson plan is Round 1-focused, **not full coverage of all later-round material**; examples of broader material are not guaranteed to be irrelevant, and organizers may update their guidance. Add a separate later-round extension if that becomes a goal.

## Diagnostic and progress status (reset for Nov 24, 2026 / 11/24/2026 start)

- **Reset state:** This workspace has been reset for a new learner starting on **November 24, 2026 (11/24/2026)**. Currently **0 of 153 sublessons** have been started, and `DIAG-BASELINE` is `Not started`.
- **Baseline calibration:** Start with the closed-book baseline diagnostic in `exercise_bank.md` Part I (or report prior math and Python familiarity in chat). Use the diagnostic and topic check-ins to calibrate depth and pacing across algebra/logarithms, calculus, linear algebra, probability/statistics, classification metrics, and Python tracing.
- **Topic-start checks:** Because the baseline diagnostic does not test every skill in the seven official categories, assess prior familiarity at the start of each future topic, teach unfamiliar concepts carefully from first principles, and adapt depth from observed work and separate-chat companion reports when available.
- **Holdout status:** Both the official 2026 Round 1 paper (`uploads/usaaio-2026-round-1-problems.pdf`) and the official 2027 practice sample (`https://contest.usaaio.org/practice`) are unattempted and unexposed in this reset workspace.

## Practical safeguard: depth AND breadth

From the **Nov 24, 2026 (11/24/2026)** start date to the **Feb 19, 2027** exam, there are **87 calendar days (~12.4 weeks)**. At roughly 18 study hours/week, the theoretical maximum is ~224 hours (a planning baseline, not guaranteed availability). The realistic risk is not that 153 is numerically too small; it is running out of time before reaching and practicing later skills.

At regular, low-pressure check-ins, compare actual time and learning progress with the remaining calendar (`dated_lesson_tracker.xlsx`). Keep detailed explanations, but if time tightens, prioritize **basic working competence across every published Round 1 heading**, including basic SVM/trees/ensembles/k-means and Hoeffding rather than silently skipping entire named examples. Temporarily defer sophisticated proofs and advanced extensions, not core coverage. Use compact original mixed questions, independent recall, CPU code and clean-runtime checks as prerequisites are learned; don't wait for every sublesson to be finished before practicing across topics. Preserve both official holdouts until the learner chooses to attempt them.

When evidence is available, check readiness in three ways: (1) fresh independent reasoning and math, (2) practical coding, debugging and artifact tests, and (3) mixed timed practice under applicable restrictions. A lesson completed or an AI companion report alone is not a mastery certificate. Reassess any mapping if the official list changes or performance reveals a missing skill.

## Sources

- Official Round 1 categories and exam format: https://www.usaaio.org/usa-na-aio/2027
- Broader official syllabus and examples: https://www.usaaio.org/syllabus
- Current course descriptions: `complete_topic_syllabus.md`
- Learner evidence and actual reported time: `progress_tracker.csv`
