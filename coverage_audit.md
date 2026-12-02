# Coverage audit: 2027 Round 1 syllabus and the attached 2026 paper

> **Holdout warning:** The item-by-item 2026 section below reveals each question’s skill areas and some restrictions. Even without numbers or solutions, this can spoil aspects of the paper. Avoid that section until after you have attempted the holdout. For a holdout-safe check, use `round1_coverage_check.md`.

**Purpose:** Identify which specific proposed sublessons address the officially named Round 1 categories and the skills/restrictions in each item of the attached 2026 paper. This is a mapping of a *plan*, not a claim that the lessons have already been taught, that every one has sufficient practice, or that an unseen 2027 exam is predictable. Both the 2026 paper (`uploads/usaaio-2026-round-1-problems.pdf`) and the official 2027 sample remain unattempted, unseen holdouts in this reset workspace. This crosswalk omits numerical data, answer choices and solutions.

## Round 1 versus the complete multi-round syllabus

The [official 2027 Round 1 page](https://www.usaaio.org/usa-na-aio/2027) selects seven sections of the [broader syllabus](https://www.usaaio.org/syllabus); the Round 2 description lists all syllabus topics. The broad syllabus also includes AI ethics/alignment, transformers/attention, broader NLP such as pretraining/fine-tuning, object detection, UNet, autoencoders, VAEs, GANs and diffusion. Those **are not comprehensively included** in this Round 1–focused plan, except for some embedding work. We have not established they are listed as Round 1 requirements; broader or later-round preparation would need additional lessons.

| Official Round 1 category | Course location | Audit observation |
|---|---|---|
| Markdown in Google Colab | 2.1 and 22.6 | Text cells, snippets, equations and explanations. |
| Mathematical foundations | 1, 3–7, 14–15; 6.7 | Linear algebra, probability, multivariable derivatives, convexity and duality. **Duality was under-specified and has been added as 6.7.** |
| Basic coding | 2, 8–9, 12; 9.6 | Python, NumPy, pandas, scikit-learn, matplotlib; **seaborn has now been explicitly added as 9.6.** |
| Machine learning | 10–15; 14.8 | Regression, classifiers, ensembles, clustering, PCA and validation. **A NumPy PCA class from scratch was under-specified and is now 14.8.** |
| Advanced deep-learning coding | 16, 18, 20, 22 | PyTorch modules, autograd, CPU, training, model inspection and inference. |
| Deep-learning foundations | 17–18 | MLPs, layers, forward/backpropagation, initialization and regularization. |
| Basics of CNNs | 19–20 | Convolutions, pooling, shapes, parameter counts, receptive fields and residual models. |

The official categories are broad and open-ended; mapping each heading and named example does **not** prove that every possible technique, style of problem, or level of difficulty has been anticipated. Make topic 6.7 part of core Round 1 coverage, while keeping advanced duality proofs as a stretch; the syllabus explicitly names duality.

## Attached 2026 paper — complete spoiler-free crosswalk

The attached PDF has 24 pages and nine problems. Recounted from its text: **35 numbered subparts plus standalone Problems 6 and 9 = 37 addressable items**. The topic summaries and restrictions below are high-level but can still reveal aspects of the questions. Verify exact restrictions from each actual problem only when you attempt the holdout. References use `complete_topic_syllabus.md` section numbers.

| Item | Skill area | Restriction or expected form | Proposed sublessons |
|---|---|---|---|
| P1.1 | Unsupervised vs supervised | 5-option conceptual MCQ | 10.1 |
| P1.2 | L1/L2 regularization and sparsity | 5-option conceptual MCQ | 11.3 |
| P1.3 | Bias–variance and complexity | 5-option conceptual MCQ | 11.2 |
| P1.4 | Imbalanced classification and F1 | 5-option conceptual MCQ | 10.4–10.5 |
| P1.5 | UMAP and neighborhoods | 5-option conceptual MCQ | 14.7 |
| P2.1 | Vector normalization | 5-option MCQ, reduced radical form | 3.3 |
| P2.2 | Scalar projection | 5-option MCQ, radical form | 3.2, 3.5 |
| P2.3 | Projection residual | 5-option MCQ, reduced vector form | 3.5 |
| P3.1 | Recover matrix from linear map | Matrix, reasoning not required | 4.2 |
| P3.2 | Rank and minimal outer-product sum | Mathematical reasoning required | 4.4, 4.6–4.7 |
| P4.1 | Differentiate tanh from definition | Mathematical derivation required | 5.3–5.6 |
| P4.2 | MSE gradient, broadcast vectorization | No additional imports, autograd, np.linalg, @, .T, or loops; violations zero | 6.4, 8.4–8.7 |
| P5.1 | Token deduplication counts | Use supplied context; no additional imports | 2.8, 21.1 |
| P5.2 | Sets and deduplication | Use supplied context; no additional imports | 2.8, 21.1 |
| P5.3 | Embedding matrix assembly | Use supplied context; no additional imports | 8.1, 21.1 |
| P5.4 | Normalize rows of embedding matrix | No np.linalg or loops; no additional imports | 8.4–8.6, 21.2 |
| P5.5 | Cosine similarity range | Conceptual; no additional imports | 3.4, 21.3 |
| P5.6 | Gram/cosine matrix identity | Mathematical expression; no additional imports | 4.3, 14.4, 21.3 |
| P5.7 | Compute similarity matrix | One line; no np.linalg, @, loops, or extra imports | 8.4–8.6, 21.3 |
| P5.8 | Diagonal of similarity matrix | Print and interpret; no additional imports | 3.3–3.4, 21.3 |
| P5.9 | Nearest non-self neighbor dictionary | Exclude self; no additional imports | 2.7–2.8, 21.3 |
| P5.10 | Invertibility from rank bound | Mathematical proof, no coding | 4.6, 14.4 |
| P5.11 | SVD extraction | np.linalg.svd allowed here; no additional imports | 14.3, 21.4 |
| P5.12 | Spectral decomposition from SVD | Use SVD factors; no additional imports | 14.2–14.4, 21.4 |
| P5.13 | Frobenius norm from singular values | Proof required; no additional imports | 14.5, 21.4 |
| P5.14 | Optimal low-rank Gram approximation | Construct rank-r representation; no additional imports | 14.5, 21.4 |
| P5.15 | Rank/error plot | Plot relative squared error; no additional imports | 9.5, 14.5, 21.4 |
| P6 | CNN feature-map depth ordering | Visual reasoning required | 19.5 |
| P7.1 | PyTorch threshold activation | Custom nn.Module | 16.5–16.6 |
| P7.2 | Variance-preserving initialization | Mathematical reasoning required | 7.7, 17.5 |
| P7.3 | Custom linear module | Weight and optional bias initialization | 16.5, 17.1, 17.5 |
| P7.4 | Geometric classification network | Only specified custom threshold/linear modules, fixed weights, specified input/output shapes | 3.6, 16.5–16.6, 17.6 |
| P8.1 | Count learnable pretrained-model parameters | Use numel | 19.3, 20.1, 20.3 |
| P8.2 | Trace intermediate CNN tensor shape | Specified input and layer | 19.2–19.4, 20.2 |
| P8.3 | Count convolution parameters | No numel; reasoning required | 19.3, 20.3 |
| P8.4 | Truncate/freeze network and attach classifier | Specified pretrained architecture and module cutoff | 20.1–20.5 |
| P9 | End-to-end tabular classifier and inference | kNN only supervised model; permitted libraries; CPU notebook, function and Markdown report | 9.1–9.3, 10.2–10.6, 12.1–12.5, 22.1–22.6 |

## Limits and next steps

1. **Not yet taught:** the crosswalk shows planned lessons and readiness checks. The teaching, exercises and tests still need to be delivered starting from **Nov 24, 2026 (11/24/2026)**.
2. **Unseen 2027 sample:** not evaluated. Once you take it, we can map its actual content and adjust the plan without prematurely spoiling it.
3. **Unknown future problems:** the organizer could ask new variants or emphasize different aspects of the broad published categories. No audit can guarantee complete coverage of an unreleased contest.
4. **Pacing (11/24/2026 to 02/19/2027):** 153 sublessons across **87 calendar days (~12.4 weeks)** are ambitious for roughly 18 hours/week (~224 theoretical hours). Do a weekly pace check against `dated_lesson_tracker.xlsx` and prioritize core skills and basic applications before advanced optional proofs. Schedule a representative practice and clean-run rehearsal even if you haven't finished every sublesson.
5. **Sources:** [official syllabus](https://www.usaaio.org/syllabus), [official 2027 Round 1 page](https://www.usaaio.org/usa-na-aio/2027), and the attached `uploads/usaaio-2026-round-1-problems.pdf`.
