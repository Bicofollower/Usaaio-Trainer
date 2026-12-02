# Exercise bank — optional practice reference

> **Current instructions (reset for Nov 24, 2026 / 11/24/2026 start):** This bank provides the initial baseline diagnostic (`DIAG-BASELINE`), original practice drills, mastery gates, timed sprints, and reference checkpoints. The original `W01`–`W15` numbering comes from an earlier 15-week draft; for the **Nov 24, 2026 to Feb 19, 2027** window (**87 calendar days / ~12.4 weeks**), use `complete_topic_syllabus.md`, `progress_tracker.csv`, and `dated_lesson_tracker.xlsx` as authoritative, and select drills by topic after learning their prerequisites. Both the 2026 PDF and 2027 sample remain unattempted, unseen holdouts. Reference checkpoints for original drills and gates appear at the bottom; do not read them before trying.

Do the diagnostic first (scheduled for **Nov 24, 2026 / 11/24/2026**). The 2026 PDF (`uploads/usaaio-2026-round-1-problems.pdf`) and 2027 sample (`https://contest.usaaio.org/practice`) remain reserved until their holdout attempts in Topic 24. Reference checkpoints for original drills and gates appear only at the bottom; do not scroll there while working.

## Part I — Diagnostic questions only
75 minutes, closed book, no calculator or code. A 15m, B 15m, C 20m, D 15m, E 10m. Record Section C cold answers at 15m before reading its joggers; record changes separately during final 5m.

- **DIAG-A1**: Compute sum from k=0 through 4 of (2k−3)².
- **DIAG-A2**: For z=(ln2,ln3,ln5), p_i=exp(z_i)/sum exp(z_j), zero-based i. Find 1000p_2. Does adding constant c to all z change it? Explain.
- **DIAG-A3**: If ln(e^(2x)+3e^x−4)=2x, find 90e^(2x); check the log domain.
- **DIAG-A4**: For f(w)=3w²−18w+40, find the minimizer w*, minimum and their sum.
- **DIAG-A5**: Give strict inequalities describing the interior of the triangle (0,0),(6,0),(0,4).
- **DIAG-B1**: Differentiate σ(z)=1/(1+e^(−z)), then find 1000σ′(0).
- **DIAG-B2**: For g(z)=ln(1+e^(2z)), write g′(ln3)=p/q in lowest terms and give p+q.
- **DIAG-B3**: For L=(2w1+w2−5)²+4w2², find ∇L at (1,2) and sum its entries.
- **DIAG-B4**: Gradient descent on f(w)=(w−1)^4 begins w=4 with η=1/36. Find the next iterate.
- **DIAG-B5**: If y=u²+3u and u=2x−1, find dy/dx at x=2.
- **DIAG-C1**: For u=(2,−3,6), find Euclidean norm and unit vector.
- **DIAG-C2**: For u=(2,−3,6), v=(3,4,k), find k for orthogonality.
- **DIAG-C3**: For B=[[1,0,−2],[3,−1,4]], x=(2,5,−1)ᵀ, find Bx and shape.
- **DIAG-C4**: For M=[[3,c],[6,8]], find c making M singular.
- **DIAG-C5**: P is 5×3 and Q is 3×4. Find shape of (PQ)ᵀ and express it in terms of transposes.
- **DIAG-D1**: Disease prevalence .02, sensitivity .95, false-positive rate .05. Find P(disease|positive)=p/q reduced and p+q.
- **DIAG-D2**: Independent X,Y have means 2,−1 and variances 5,3. Find mean and variance of Z=2X−3Y+4.
- **DIAG-D3**: For population [2,2,8,8], find mean and population standard deviation, then standardize x=11.
- **DIAG-D4**: Independent sensors fail with probabilities .2 and .3. Find 100 times probability at least one fails.
- **DIAG-D5**: TP=12, FP=8, FN=4, TN=176. Find precision, recall, positive-class F1; explain why all-negative accuracy can mislead.
- **DIAG-E1**: Trace: nums=[4,-1,7,0,3,-2]; acc=0; for i in range(len(nums)): if i%2==0 and nums[i]>0: acc+=nums[i]. What is acc?
- **DIAG-E2**: grid=[[1,2,3],[4,5,6]]; out=[]; for c in range(3): col_sum=0; for r in range(2): col_sum+=grid[r][c]; out.append(col_sum) after inner loop. What is out?
- **DIAG-E3**: vals=[3,1,4,1,5,9,2,6,5]. Starting best_val=best_idx=−1, scan left to right and update both only when current value is strictly greater. What are final index and value?

### Section C joggers — read ONLY after recording your cold attempt
Norm: √(sum of squares); unit vector: divide by norm. Orthogonal means dot product zero. Matrix multiplication is row-dot-column. A square matrix is singular iff its determinant is zero. (PQ)ᵀ=QᵀPᵀ.

Share your cold and jogged Section C answers and approximate elapsed time in chat so your tutor can score the diagnostic and update `DIAG-BASELINE` in `progress_tracker.csv`.

## Part II — Original drills

### Set 01 (Topics 01–03: Python basics, vectors & projections)
- **EX-W01-01**: Write a function returning Celsius for Fahrenheit, and test 32 and 212.
- **EX-W01-02**: Write a function returning the mean of three numbers; test 1, 2, 6.
- **EX-W01-03**: Implement ReLU using an if statement; test -2, 0, 3.
- **EX-W01-04**: Implement a threshold returning 1 for x >= 0 and 0 otherwise; test boundary.
- **EX-W01-05**: Compute sum and mean of [2, -1, 5, 6] using a loop, not sum.
- **EX-W01-06**: Implement first argmax index for a nonempty list without max or argmax; test [3,8,8,1].
- **EX-W01-07**: Count tokens in [a,b,a,c,b,a] using a dict.
- **EX-W01-08**: Compare list(set(tokens)) with ordered deduplication using dict.fromkeys; describe ordering.
- **EX-W01-09**: For u=(2,-1,2), compute L1, L2, Linf norms.
- **EX-W01-10**: Find unit vector parallel to u=(2,-1,2).
- **EX-W01-11**: Find angle cosine between u=(1,1) and v=(1,-1).
- **EX-W01-12**: For x=(4,5,-2), u=(2,-1,2), compute projection onto u and orthogonal residual.

### Set 02 (Topics 02, 04, 08: Files, classes, matrices & NumPy vectorization)
- **EX-W02-01**: Handle a malformed float input with try/except, then report a safe error.
- **EX-W02-02**: Write then read a three-row CSV with Python csv module; ensure newline handling.
- **EX-W02-03**: Implement LinearScaler.fit storing training mean and transform subtracting it.
- **EX-W02-04**: Build a child class with an overridden method and explain self.
- **EX-W02-05**: Create a 3x4 array of 0..11; select the second row and last column.
- **EX-W02-06**: For that array, create a mask for entries divisible by 3.
- **EX-W02-07**: For X shape (5,3), give shapes of X.sum(axis=0), X.sum(axis=1), and keepdims=True in each case.
- **EX-W02-08**: Reshape np.arange(12) into (3,4), then transpose; give both shapes.
- **EX-W02-09**: Normalize each nonzero row of X using NumPy without loops, @, or np.linalg.
- **EX-W02-10**: Compute pairwise row dot products of X shape (N,D) without loops, @, .T or linalg.
- **EX-W02-11**: Write the matrix of T(x)=(2x0-x2, x1+3x3, -4x0+2x2).
- **EX-W02-12**: Give a nonzero null vector for that matrix.
- **EX-W02-13**: Find a minimal outer-product decomposition of that matrix and justify minimality.
- **EX-W02-14**: Prove a 7x7 matrix of rank at most 4 is singular.

### Set 03 (Topics 05–09: Calculus, gradients, probability & pandas)
- **EX-W03-01**: Differentiate log(1+exp(2x)).
- **EX-W03-02**: Derive derivative of sigmoid from its exponential definition.
- **EX-W03-03**: Compute gradient of f(a,b)=(2a+b-5)^2+4b² at (1,2).
- **EX-W03-04**: Find the Jacobian of (x²+ y, xy) at (2,3).
- **EX-W03-05**: Derive gradient of mean squared error (1/N) sum (x_n·w-y_n)².
- **EX-W03-06**: Code ridge gradient for loss (1/(2N)) sum (x_n·w-y_n)² + λ||w||²/2 without loops, @, .T or linalg.
- **EX-W03-07**: One GD step for f(w)=(w-1)² from w=4 with η=0.1.
- **EX-W03-08**: State subgradient of |w| at w=0; explain L1 sparsity.
- **EX-W03-09**: Load a CSV, select a column with .loc, fill missing values using training median.
- **EX-W03-10**: For a Series indexed [4,7], distinguish .loc[4] from .iloc[0].
- **EX-W03-11**: A 2% base rate, sensitivity .95, false positive rate .05: calculate posterior after positive.
- **EX-W03-12**: Compute probability of at least one failure for independent probabilities .2 and .3.
- **EX-W03-13**: If independent fair coins are tossed 3 times, probability of exactly 2 heads?
- **EX-W03-14**: Independent X,Y with variances 5,3: compute Var(2X-3Y+4).

### Set 04 (Topics 09, 11, 14: Eigenvalues, SVD, least squares & regularization)
- **EX-W04-01**: Compute determinant and trace of [[2,1],[1,2]].
- **EX-W04-02**: Find eigenvalues of [[2,1],[1,2]].
- **EX-W04-03**: Show xᵀ Aᵀ A x >= 0.
- **EX-W04-04**: Give a symmetric matrix with a negative eigenvalue.
- **EX-W04-05**: If W=UΣVᵀ, give eigenvalues of WWᵀ.
- **EX-W04-06**: For W shape (200,8), bound rank of WWᵀ.
- **EX-W04-07**: For singular values 5,4,3,2,1, find ||WWᵀ||F².
- **EX-W04-08**: For those singular values find rank-2 relative squared Frobenius error of WWᵀ.
- **EX-W04-09**: Make a 60-second OBS recording of display and webcam; play it back.
- **EX-W04-10**: Merge a feature table with a unique ID table; verify row count and missing keys.
- **EX-W04-11**: Explain bias and variance changes as model flexibility increases.
- **EX-W04-12**: Solve least squares for X=[[1,0],[0,1]], y=[2,3].
- **EX-W04-13**: Describe what breaks if XᵀX is singular and give one remedy.
- **EX-W04-14**: Compare ridge and lasso penalties and expected sparsity.

### Set 05 (Topics 10–12: Classification metrics, kNN & leakage-free pipelines)
- **EX-W05-01**: For logits [0,ln 2], calculate softmax.
- **EX-W05-02**: Write binary cross-entropy for y=1, predicted probability .8.
- **EX-W05-03**: For TP=12 FP=8 FN=4 calculate precision, recall, positive F1.
- **EX-W05-04**: Explain macro-F1 vs positive-class F1.
- **EX-W05-05**: Find 1-NN for training x=[0,2,5], labels=[0,1,1], test x=1.8.
- **EX-W05-06**: Why standardize before Euclidean kNN?
- **EX-W05-07**: Design stratified 5-fold CV with scaler inside pipeline.
- **EX-W05-08**: Identify leakage if imputation median is computed before CV.
- **EX-W05-09**: Draft a concise proctor confirmation request with site, date, internet and software requirements.
- **EX-W05-10**: Check registration and fee waiver status on official portal; record confirmation.
- **EX-W05-11**: Build a sklearn pipeline with imputer, scaler, kNN and stratified CV using a public dataset.
- **EX-W05-12**: Tune k in {3,5,7} on training folds only; report fold scores.
- **EX-W05-13**: Time a full kNN pipeline, then verify prediction length and index.

### Set 06 (Topics 13–15: Trees, ensembles, SVM, k-means, PCA & Hoeffding)
- **EX-W06-01**: Compute Gini impurity for class probabilities .25 and .75.
- **EX-W06-02**: Compute binary entropy for balanced labels, in bits.
- **EX-W06-03**: Explain why bagging reduces variance.
- **EX-W06-04**: Contrast random forests and boosting.
- **EX-W06-05**: Compute hinge loss for y=1 and score -0.5.
- **EX-W06-06**: Show kernel k(x,z)=x·z is PSD.
- **EX-W06-07**: Apply Hoeffding: 2 exp(-2n(.05)²) <= .02; smallest integer n?
- **EX-W06-08**: Distinguish empirical risk from generalization risk.
- **EX-W06-09**: Write the k-means objective and centroid update.
- **EX-W06-10**: Explain why k-means is sensitive to feature scaling and initialization.
- **EX-W06-11**: Center 2D data and describe PCA first component.
- **EX-W06-12**: Explain explained variance ratio from singular values.
- **EX-W06-13**: Contrast PCA with UMAP and t-SNE.
- **EX-W06-14**: Train/test split, choose metric, fit kNN pipeline and explain no leakage.

### Set 07 (Topics 16–18: PyTorch foundations, neural networks & initialization)
- **EX-W07-01**: Make a torch tensor of shape (2,3), sum along rows.
- **EX-W07-02**: Convert a NumPy array to a tensor, and explain potential shared memory.
- **EX-W07-03**: For x=2 with requires_grad, compute backward on x³.
- **EX-W07-04**: Explain detach vs no_grad.
- **EX-W07-05**: Implement nn.Module with an nn.Parameter and forward method.
- **EX-W07-06**: Implement threshold module for x>=0.
- **EX-W07-07**: For independent zero-mean weights and unit-variance inputs, find weight variance to preserve preactivation variance with C inputs.
- **EX-W07-08**: For symmetric zero-mean inputs through ReLU, derive weight std to preserve second moment with C inputs.
- **EX-W07-09**: Build a fixed two-layer threshold network for x>=0 and y>=0.
- **EX-W07-10**: Build XOR threshold network and test four inputs.
- **EX-W07-11**: Create TensorDataset and DataLoader with batch size 16.
- **EX-W07-12**: Implement a CPU training step with optimizer zero_grad, backward, step.
- **EX-W07-13**: Explain logits expected by BCEWithLogitsLoss and CrossEntropyLoss.
- **EX-W07-14**: For y=w2 ReLU(w1 x), x=2,w1=3,w2=4, compute derivatives.

### Set 08 (Topics 18–20: Regularization layers, CNNs & pretrained modifications)
- **EX-W08-01**: Explain dropout behavior in train vs eval.
- **EX-W08-02**: Explain batchnorm train/eval statistics and frozen parameters.
- **EX-W08-03**: Compute conv output size for H=32, kernel=3, stride=2, padding=1.
- **EX-W08-04**: Compute 2x2 cross-correlation of [[1,2],[3,4]] with [[1,0],[0,-1]].
- **EX-W08-05**: Count parameters of Conv2d(3,32,5,bias=False).
- **EX-W08-06**: Count parameters of Conv2d(32,64,3,bias=True).
- **EX-W08-07**: Give output shape of AdaptiveAvgPool2d((1,1)) on (B,64,16,16).
- **EX-W08-08**: Explain typical early vs late CNN features.
- **EX-W08-09**: Explain why residual branches need compatible shapes.
- **EX-W08-10**: Count learnable batchnorm parameters for 32 channels.
- **EX-W08-11**: Load a torchvision architecture without weights, replace final layer with five outputs.
- **EX-W08-12**: Freeze a backbone but train its new head.
- **EX-W08-13**: Trace custom stack input (B,3,128,128): conv5 stride2 pad2 32 channels, pool2 stride2, conv3 stride2 pad1 64 channels.
- **EX-W08-14**: Sum learnable params in previous stack, with BN(32), conv1 no bias and conv2 bias.

### Set 09 (Topics 21–23: Embeddings, CPU inference & contest formatting)
- **EX-W09-01**: Save a torch state_dict and reload on CPU into the same architecture.
- **EX-W09-02**: Explain why source class and preprocessing must accompany a state_dict.
- **EX-W09-03**: Read official trained-model instructions and draw artifact dependency graph.
- **EX-W09-04**: Create tiny train/inference files following official current instructions and run fresh.
- **EX-W09-05**: Normalize nonzero embedding rows and compute cosine Gram matrix.
- **EX-W09-06**: Find most similar non-self neighbor for each embedding.
- **EX-W09-07**: Build CPU kNN baseline for a small tabular dataset.
- **EX-W09-08**: Outline a 35-minute CPU classification plan.
- **EX-W09-09**: Encode integer 7 and integer 99 as three-digit answers.
- **EX-W09-10**: Reduce 84/126, then compute gcd.
- **EX-W09-11**: Run SPRINT-P1-01 using Part IV; log attempted/blank.
- **EX-W09-12**: Run SPRINT-P2-01 using Part IV; test in a clean CPU runtime.
- **EX-W09-13**: Re-solve two slowest items from sprint, without notes.

### Set 10 (Mixed synthesis across math & code)
- **EX-W10-01**: For A shape 8x3, what maximum rank can AAᵀ have?
- **EX-W10-02**: Show best rank-r approximation error of PSD Gram under Frobenius squared.
- **EX-W10-03**: Derive gradient of ||Xw-y||²/(2N).
- **EX-W10-04**: For C independent unit-variance inputs and zero-mean weights std 1/sqrt(C), find output variance.
- **EX-W10-05**: Compute posterior with prevalence .02, sensitivity .95, false positive .05.
- **EX-W10-06**: Explain MLE versus MAP.
- **EX-W10-07**: Code pairwise distances without loops or @.
- **EX-W10-08**: Code column means, row norms, and masked argmax without loops.
- **EX-W10-09**: Verify registration, waiver/payment, proctor venue and actual contest login.
- **EX-W10-10**: Build fixed threshold module and test boundary behavior.
- **EX-W10-11**: Write CNN shape and parameter test.
- **EX-W10-12**: Train and reload a small CPU model in a fresh process.

### Set 11 (Topic 23: Contest strategy & Sprint 1)
- **EX-W11-01**: Compute EV of choosing when correctness probability p; derive break-even vs blank.
- **EX-W11-02**: Create two-pass plan for 20 questions in 60 minutes.
- **EX-W11-03**: Execute SPRINT-P1-01 and record score.
- **EX-W11-04**: Execute SPRINT-P2-01 with CPU and restrictions.
- **EX-W11-05**: Classify every error as concept, execution, timing, constraint, or formatting.
- **EX-W11-06**: Reimplement two failed functions from scratch, then compare results.
- **EX-W11-07**: Write five formulas from memory and check.

### Set 12 (Topic 24: Post-mock repair & Sprint 2)
- **EX-W12-01**: Repair worst linear-algebra error from mock 1 with new numbers.
- **EX-W12-02**: Repair worst probability/calculus error from mock 1.
- **EX-W12-03**: Repair worst NumPy constraint failure from mock 1.
- **EX-W12-04**: Repair worst PyTorch or model packaging failure.
- **EX-W12-05**: Execute SPRINT-P1-02.
- **EX-W12-06**: Package a tiny CPU model following current official model instructions in 50 minutes.
- **EX-W12-07**: Open practice portal login only; do not open sample problems before mock.

### Set 13 (Topic 24: Sample analysis & edge-case drills)
- **EX-W13-01**: Record observed sample question format without copying solutions into future mock notes.
- **EX-W13-02**: Compare sample and official current rules, noting any differences.
- **EX-W13-03**: For rank-deficient W with singular values 4,2,0, compute rank of WWᵀ and nonzero eigenvalues.
- **EX-W13-04**: Explain nonuniqueness of singular vectors for repeated singular values.
- **EX-W13-05**: Find convolution output for H=31,k=3,s=2,p=2,dilation=2.
- **EX-W13-06**: Explain a stride-2 residual skip with changing channels.
- **EX-W13-07**: Explain one-hot encoding when test data has unseen categories.
- **EX-W13-08**: Explain threshold tuning without test leakage.
- **EX-W13-09**: Record and upload a rehearsal OBS video privately; test access from another account.

### Set 14 (Topic 25: Cold retests & final verification)
- **EX-W14-01**: Redo five hardest math mistakes without notes.
- **EX-W14-02**: Redo five hardest probability mistakes without notes.
- **EX-W14-03**: Implement row normalization with zero-row guard.
- **EX-W14-04**: Create a prediction Series matching a non-default test index.
- **EX-W14-05**: Rebuild and test a frozen PyTorch backbone plus trainable head.
- **EX-W14-06**: Save and load model state in clean CPU runtime.
- **EX-W14-07**: Obtain final written proctor confirmation of date, room and access.

### Set 15 (Topic 25: Final exam-week taper)
- **EX-W15-01**: Retrieve five formulas and two personal errors without notes.
- **EX-W15-02**: Repeat documented clean-runtime CPU model packaging exercise.
- **EX-W15-03**: Review top ten personal errors; rehearse three-digit format and EV rule.

## Part III — Closed-book mastery gates
Allow 45–60 minutes. 10 points per numbered task, 30 total; target ≥24/30, with no critical code-constraint or clean-run failure. For ≤10h track take 30 minutes and do tasks 1 and 2; pass ≥16/20 plus all mandatory constraint checks. Score after completion against checkpoints below. If below target, spend the next study block repairing the two biggest gaps and repeat with changed numbers 48h later.

**GATE-W01**: 1. Compute projection and residual for x=(5,-1,4), u=(1,2,-2). 2. Implement first argmax in [2,5,5,1] without max. 3. Count occurrences in [a,b,a,c].

**GATE-W02**: 1. Normalize nonzero rows of X using no loops, @, or linalg. 2. Prove a 7×7 matrix of rank ≤4 is singular. 3. Give shape of X[:,None,:]*X[None,:,:] for X=(N,D).

**GATE-W03**: 1. Differentiate mean squared error with respect to w. 2. Compute Bayes posterior for prevalence .02, sensitivity .95, FPR .05. 3. Find Var(2X-3Y) for independent variances 5,3.

**GATE-W04**: 1. Give Gram eigenvalues when W singular values are 5,4,3,2,1. 2. Find relative squared rank-2 Frobenius error. 3. Explain ridge versus lasso.

**GATE-W05**: 1. Construct leakage-free kNN validation pipeline. 2. Compute macro-F1 for TP=12,FP=8,FN=4,TN=176. 3. Explain why distance scaling matters.

**GATE-W06**: 1. Compute Gini for (.25,.75). 2. Solve Hoeffding 2exp(-2n*.05²)≤.02. 3. Explain k-means centroid update.

**GATE-W07**: 1. Implement torch threshold with explicit zero boundary. 2. Derive variance-preserving weight std for C independent unit-variance inputs. 3. Run a one-step CPU training loop.

**GATE-W08**: 1. Compute conv size H=32,k=3,s=2,p=1. 2. Count Conv2d(3,32,5,bias=False) parameters. 3. Freeze a model backbone and replace its head.

**GATE-W09**: 1. Save/load a CPU state_dict in fresh runtime. 2. Build non-self cosine argmax with diagonal masking. 3. Give three-digit encoding of 9.

**GATE-W10**: 1. Prove Gram rank bound. 2. Derive mean squared-error gradient. 3. Run a pipeline or module in clean CPU runtime.

**GATE-W11**: 1. Compute break-even guess probability. 2. Re-solve hardest official 2026 mock error without notes. 3. Verify no forbidden coding operations on one corrected solution.

**GATE-W12**: 1. Calculate expected score for p=.1 and blank. 2. Re-solve hardest 2027 sample error without notes. 3. Verify prediction input/output contract in fresh runtime.

**GATE-W13**: 1. Compute dilated convolution H=31,k=3,s=2,p=2,d=2. 2. Explain test-time unseen categories. 3. Re-solve your worst mock 3 error.

**GATE-W14**: 1. Explain blank/guess threshold. 2. Run one clean CPU save/load and prediction test. 3. Re-solve two recurring errors cold.

## Part IV — Timed sprints, mocks and event wrappers
**SPRINT-P1-01**: 60m, closed-book; 20 questions, one each EX-W01-09, 10, 11; W02-07, 11, 14; W03-01, 03, 11, 12, 14; W04-01, 02, 07, 08; W05-03, 04; W06-01, 02, 07. Each worth 7.5; wrong 0, blank 1.5. These are short-answer and proof prompts, not genuine five-option or three-digit questions: use them only to rehearse timing and scoring, not interface fidelity. Treat multi-part prompts as a single all-or-nothing question. Record attempts, score, time and errors.
**SPRINT-P1-02**: 60m, closed-book; 20 questions: EX-W01-10,12; W02-11,14; W03-02,04,07,13; W04-03,05,06,08; W05-01,03,04; W06-01,05,07; W08-03,05. Score as above; these prompts are not in the official answer-entry format. Some items repeat; this is deliberate retrieval, so do not interpret scores as unseen.
**SPRINT-P2-01**: 75m CPU. 25m EX-W02-09–10 (no loops, @, np.linalg, or .T); 25m EX-W03-06 (same restrictions); 25m EX-W07-05–06 and test shape/boundaries. 100 points: normalization 20, pairwise products 20, gradient 30, module 20, clean CPU test 10; prohibited operation in a restricted task gives 0 on that task.
**MOCK-01-2026PDF**: On the planned mock date (Topic 24.1) open the attached PDF (`uploads/usaaio-2026-round-1-problems.pdf`). This is the **2026 format**, not a 2027-format prediction: preserve the paper’s own instructions and points. Budget the scheduled four-hour study block including attempt and recording partial results; if the paper’s instructions prescribe a different duration, honor it where feasible and record any deviation. Do not use 2027 scoring or claim equivalent predictive score. No solutions supplied here.
**MOCK-02-2027SAMPLE**: On Jan 30, 2027 (Topic 24.2) open the official sample at https://contest.usaaio.org/practice . Practice credentials shown on that portal: test ID 0001, code abcdefg; verify current instructions. Use 60m Part 1 and 75m Part 2 where feasible, 30m reset if both start at earliest allowed times. Record sample length/format and any differences; the sample may not itself be a full-length exam. No sample answers supplied here.
**MOCK-03-CUSTOM**: Start 9:00 a.m.: 60m SPRINT-P1-02 (20 items; includes prior practice, not unseen), then 30m reset to 10:30, then 75m SPRINT-P2-01. Record repeat exposure and score separately; verify clean runtime. Use 9:00 a.m. PST start where possible. This is a rehearsal, not an independent score forecast or a faithful reproduction of official item types.
**MOCK-04-CUSTOM**: 30m; solve EX-W13-03–08 and gate W13, no notes. Score six drills 10 each and gate 40; correctness plus explicit edge cases. Check afterward.
**MOCK-05-DRESS**: 9:00 a.m. PST full procedure: 60m SPRINT-P1-01, 30m reset, 75m SPRINT-P2-01, then remain in monitored setup through noon and debrief. Previously seen items: do not interpret score as unseen readiness. Include full-display/face recording and site-compatible setup without uploading sensitive data.
**CHECKLIST-EVE**: Charge laptop, pack charger and pens, test single monitor, camera and OBS recording; authenticate accounts before start; confirm location and arrival, sleep. Do not bring prohibited devices or personal paper.
**EXAM-ROUND1-PART1**: Feb 19, 2027, 9:00–9:15 a.m. PST start; 60m, closes 10:15; cannot leave before 9:30. Lockdown: stay in app. Three-digit fill-ins.
**EXAM-ROUND1-PART2**: Feb 19, 2027, 10:30–10:45 a.m. PST start; 75m, closes noon; cannot leave before 11:00. CPU only; only permitted documents and resources, maintain monitoring.
**SUBMIT-SUPPLEMENTARY**: Upload OBS recording and other requested documents, verify accessible links, submit in official supplementary exam before Feb 20, 2027 8:59 p.m. PST (11:59 p.m. ET). Verify current official instructions.

---
## Part V — Original exercise and gate reference checkpoints
STOP: do not read before attempting the relevant items. These are concise checks, not official exam/sample solutions.
- **EX-W01-01**: (F-32)*5/9; outputs 0 and 100.
- **EX-W01-02**: (a+b+c)/3 = 3.
- **EX-W01-03**: max(0,x), outputs 0,0,3.
- **EX-W01-04**: 0 maps to 1; negative maps to 0.
- **EX-W01-05**: sum 12, mean 3.
- **EX-W01-06**: Update on strictly greater; index 1.
- **EX-W01-07**: a:3, b:2, c:1.
- **EX-W01-08**: Set order is not a reliable insertion-order contract; dict.fromkeys preserves first appearances.
- **EX-W01-09**: 5, 3, 2.
- **EX-W01-10**: (2,-1,2)/3.
- **EX-W01-11**: 0; vectors are orthogonal.
- **EX-W01-12**: projection=(-2,1,-2)/9, residual=(38,44,-16)/9; dot residual with u is zero.
- **EX-W02-01**: Catch ValueError, avoid silently inventing a value.
- **EX-W02-02**: Use newline="" and csv.writer/reader.
- **EX-W02-03**: Store self.mean in fit; transform uses stored training value.
- **EX-W02-04**: self is the current instance; use super() as needed.
- **EX-W02-05**: row [4,5,6,7], column [3,7,11].
- **EX-W02-06**: [0,3,6,9] selected.
- **EX-W02-07**: (3,), (5,), (1,3), (5,1).
- **EX-W02-08**: (3,4) and (4,3).
- **EX-W02-09**: X / np.sqrt(np.sum(X*X,axis=1,keepdims=True)); specify handling for zero rows.
- **EX-W02-10**: np.sum(X[:,None,:]*X[None,:,:],axis=2), shape (N,N).
- **EX-W02-11**: [[2,0,-1,0],[0,1,0,3],[-4,0,2,0]].
- **EX-W02-12**: (1,0,2,0), since first and third components cancel.
- **EX-W02-13**: [1,0,-2]⊗[2,0,-1,0]+[0,1,0]⊗[0,1,0,3]; rank 2, so two terms necessary.
- **EX-W02-14**: Rank < dimension implies nontrivial nullspace, hence not invertible.
- **EX-W03-01**: 2exp(2x)/(1+exp(2x)).
- **EX-W03-02**: sigmoid(x)(1-sigmoid(x)).
- **EX-W03-03**: (-4,14).
- **EX-W03-04**: [[4,1],[3,2]].
- **EX-W03-05**: (2/N) Xᵀ(Xw-y).
- **EX-W03-06**: p=np.sum(X*w[None,:],axis=1); grad=np.mean((p-y)[:,None]*X,axis=0)+lam*w.
- **EX-W03-07**: w=3.4.
- **EX-W03-08**: Any value in [-1,1]; kink enables exact zeros.
- **EX-W03-09**: Compute training median only; store and reuse for validation.
- **EX-W03-10**: Both select first element in this example; loc is label, iloc position.
- **EX-W03-11**: 19/68.
- **EX-W03-12**: 1-.8*.7=.44.
- **EX-W03-13**: 3/8.
- **EX-W03-14**: 4*5+9*3=47.
- **EX-W04-01**: det 3; trace 4.
- **EX-W04-02**: 3 and 1.
- **EX-W04-03**: It equals ||Ax||²; hence PSD.
- **EX-W04-04**: diag(1,-1); symmetric but not PSD.
- **EX-W04-05**: σ_i² and extra zeros.
- **EX-W04-06**: At most 8.
- **EX-W04-07**: Sum σ⁴=979.
- **EX-W04-08**: (3⁴+2⁴+1⁴)/979 = 98/979.
- **EX-W04-09**: Inspect full screen, face, audio as required; fix omissions.
- **EX-W04-10**: Use merge validation, e.g. validate="many_to_one"; inspect unmatched keys.
- **EX-W04-11**: Typically bias decreases and variance increases; not an unconditional law.
- **EX-W04-12**: w=(2,3).
- **EX-W04-13**: Inverse unavailable; use pseudoinverse or positive ridge.
- **EX-W04-14**: L2 shrinks; L1 may produce exact zero coefficients.
- **EX-W05-01**: (1/3,2/3).
- **EX-W05-02**: -ln(.8).
- **EX-W05-03**: .6, .75, 2/3.
- **EX-W05-04**: Macro averages classwise F1 equally, including negative class.
- **EX-W05-05**: Nearest 2, label 1.
- **EX-W05-06**: Large-scale features otherwise dominate distance; fit scaler only on training fold.
- **EX-W05-07**: Pipeline(StandardScaler, KNeighborsClassifier); StratifiedKFold; fit separately per fold.
- **EX-W05-08**: Validation fold influenced preprocessing; place imputer in pipeline.
- **EX-W05-09**: Ask for written availability, eligible organization, room and network.
- **EX-W05-10**: Record actual status; do not assume waiver approval.
- **EX-W05-11**: All fit operations inside pipeline; record random seed and macro-F1.
- **EX-W05-12**: Select by mean macro-F1; retain untouched test set.
- **EX-W05-13**: pred Series length and index match X_test; rerun from clean kernel.
- **EX-W06-01**: 1-(.25²+.75²)=.375.
- **EX-W06-02**: 1 bit.
- **EX-W06-03**: Averaging imperfectly correlated models reduces prediction variance.
- **EX-W06-04**: Forests randomize and average trees; boosting sequentially fits residuals/loss gradients.
- **EX-W06-05**: max(0,1-(-.5))=1.5.
- **EX-W06-06**: Gram quadratic form equals ||sum_i c_i x_i||² >= 0.
- **EX-W06-07**: 922.
- **EX-W06-08**: Training-sample average vs expectation on the population.
- **EX-W06-09**: sum_i ||x_i-μ_assignment||²; each centroid is its assigned mean.
- **EX-W06-10**: Distance and local minima change; scale and use multiple initializations.
- **EX-W06-11**: Top eigenvector of centered covariance or top right singular vector.
- **EX-W06-12**: σ_i² / sum_j σ_j² for centered data.
- **EX-W06-13**: PCA is linear; UMAP/t-SNE are nonlinear neighborhood-oriented methods; global distances not guaranteed.
- **EX-W06-14**: Fit preprocessing and model only within train/CV folds; evaluate untouched test once.
- **EX-W07-01**: x.sum(dim=1) has shape (2,).
- **EX-W07-02**: torch.from_numpy shares compatible CPU array memory.
- **EX-W07-03**: x.grad=12.
- **EX-W07-04**: detach returns tensor disconnected from graph; no_grad disables recording inside scope.
- **EX-W07-05**: Assign nn.Parameter in __init__; return operation in forward.
- **EX-W07-06**: return (x>=0).to(x.dtype); threshold is nondifferentiable.
- **EX-W07-07**: 1/C; std 1/sqrt(C), under independence assumptions.
- **EX-W07-08**: sqrt(2/C), under independence and stated symmetry assumptions.
- **EX-W07-09**: First layer tests x>=0,y>=0; second tests sum>=2; define boundary explicitly.
- **EX-W07-10**: OR AND NOT-AND, then AND; output 0,1,1,0.
- **EX-W07-11**: TensorDataset(X,y); DataLoader(dataset,batch_size=16,shuffle=True).
- **EX-W07-12**: model.train(); zero_grad(); loss.backward(); optimizer.step().
- **EX-W07-13**: Raw binary logits and raw class logits respectively; no pre-sigmoid/softmax.
- **EX-W07-14**: ∂y/∂w1=8; ∂y/∂w2=6.
- **EX-W08-01**: Dropout randomizes in train, is disabled in eval.
- **EX-W08-02**: Train usually updates running stats; eval uses running stats; requires_grad is independent.
- **EX-W08-03**: floor((32+2-3)/2)+1=16.
- **EX-W08-04**: -3.
- **EX-W08-05**: 32*3*5*5=2400.
- **EX-W08-06**: 64*32*3*3+64=18496.
- **EX-W08-07**: (B,64,1,1).
- **EX-W08-08**: Early edges/textures, later more abstract task-specific features; not guaranteed.
- **EX-W08-09**: Elementwise addition requires matching shape or a projection/downsampling.
- **EX-W08-10**: 64 affine parameters if affine=True; running stats are buffers.
- **EX-W08-11**: For resnet18: model.fc=nn.Linear(model.fc.in_features,5).
- **EX-W08-12**: Set old backbone requires_grad_(False), create head with trainable params; handle BN eval mode separately.
- **EX-W08-13**: (B,32,64,64) → (B,32,32,32) → (B,64,16,16).
- **EX-W08-14**: 2400+64+18496=20960.
- **EX-W09-01**: torch.save(model.state_dict(),path); model.load_state_dict(torch.load(path,map_location="cpu",weights_only=True)); model.eval().
- **EX-W09-02**: A state_dict contains tensors, not complete architecture or preprocessing.
- **EX-W09-03**: Training produces weights; inference reconstructs architecture, loads weights and preprocessing; check actual required names.
- **EX-W09-04**: Verify exact documented interface, CPU, files and relative paths.
- **EX-W09-05**: W=X/np.sqrt((X*X).sum(axis=1,keepdims=True)); S=W@W.T.
- **EX-W09-06**: Set Gram diagonal to -inf, argmax per row; handle ties and zero vectors explicitly.
- **EX-W09-07**: Use train-fitted imputer/scaler and macro-F1 validation.
- **EX-W09-08**: Baseline, leakage-free validation, limited tuning, clean-run test and save.
- **EX-W09-09**: 007 and 099.
- **EX-W09-10**: gcd 42, fraction 2/3.
- **EX-W09-11**: Use sprint score and key; do not peek during attempt.
- **EX-W09-12**: Pass all listed behavioral and constraint tests.
- **EX-W09-13**: Correct derivation and executable tests; retest D+2.
- **EX-W10-01**: 3.
- **EX-W10-02**: Sum neglected σ_i⁴, where σ_i are singular values of source.
- **EX-W10-03**: Xᵀ(Xw-y)/N.
- **EX-W10-04**: 1.
- **EX-W10-05**: 19/68.
- **EX-W10-06**: MLE maximizes likelihood; MAP maximizes likelihood times prior.
- **EX-W10-07**: sum((X[:,None,:]-Y[None,:,:])**2,axis=2), with shapes N,M,D.
- **EX-W10-08**: mean axis=0; sqrt(sum squares axis=1); mask diagonal then argmax.
- **EX-W10-09**: Record verified confirmations and official deadlines; escalate unresolved items.
- **EX-W10-10**: Explicit x>=0 or x>0 consistent with specification; test zero.
- **EX-W10-11**: Hout=floor((H+2p-d(k-1)-1)/s+1); conv params Cout*(Cin/groups)*kH*kW + optional Cout.
- **EX-W10-12**: Architecture reconstructed, state loaded on CPU; predictions match in eval mode.
- **EX-W11-01**: 7.5p vs 1.5; p>0.2.
- **EX-W11-02**: Reserve final review; bank easy points, revisit hard items; random five-choice is EV tie, not a gain.
- **EX-W11-03**: Apply 7.5 correct, 0 wrong, 1.5 blank.
- **EX-W11-04**: Rerun clean and test constraints.
- **EX-W11-05**: Give one root cause and one corrective exercise per error.
- **EX-W11-06**: No notes until complete; run shape, numerical and edge tests.
- **EX-W11-07**: Check derivative, projection, gradient, Bayes, conv shape against notes.
- **EX-W12-01**: Derive fully; independently verify on a small example.
- **EX-W12-02**: Explain the failure, solve new variant, retest after two days.
- **EX-W12-03**: Run edge cases and mechanically check prohibited operations.
- **EX-W12-04**: Restart runtime, execute only submitted files, test output contract.
- **EX-W12-05**: Use its scoring instructions; record score and missed concepts.
- **EX-W12-06**: Fresh-runtime loading and correct prediction contract are mandatory.
- **EX-W12-07**: Confirm credentials and test network without exposing sample content.
- **EX-W13-01**: Update pacing and interface assumptions.
- **EX-W13-02**: Official live contest instructions govern.
- **EX-W13-03**: rank 2, eigenvalues 16,4.
- **EX-W13-04**: Any orthonormal rotation in the repeated-value subspace is valid.
- **EX-W13-05**: floor((31+4-2*(3-1)-1)/2+1)=16.
- **EX-W13-06**: Use matching stride-2 projection, e.g. 1x1 conv with compatible channels.
- **EX-W13-07**: Fit encoder on training; use handle_unknown="ignore".
- **EX-W13-08**: Choose threshold inside training validation/CV; evaluate untouched test only once.
- **EX-W13-09**: Verify full display and face, permissions and correct shareable URL; use synthetic non-sensitive data.
- **EX-W14-01**: Compare against original derivations and explain errors.
- **EX-W14-02**: Verify Bayes denominators and independence assumptions.
- **EX-W14-03**: den=np.sqrt(np.sum(X*X,axis=1,keepdims=True)); np.divide(X,den,out=np.zeros_like(X,dtype=float),where=den!=0).
- **EX-W14-04**: pd.Series(predictions,index=X_test.index).
- **EX-W14-05**: Check requires_grad flags and BN mode; run forward with correct shape.
- **EX-W14-06**: Test output equivalence and file paths.
- **EX-W14-07**: Verify eligible site, registration, site code workflow, equipment and arrival.
- **EX-W15-01**: Check against your own verified notes after recall.
- **EX-W15-02**: Load required artifacts and test callable/output in fresh session.
- **EX-W15-03**: Use 000–999 format; blind five-choice guess ties blank in expected value.
- **GATE-W01**: projection=(-5,-10,10)/9; residual=(50,1,26)/9; argmax 1; a:2,b:1,c:1.
- **GATE-W02**: X/sqrt(sum(X*X,axis=1,keepdims=True)); rank-nullity; (N,N,D).
- **GATE-W03**: 2Xᵀ(Xw-y)/N; 19/68; 47.
- **GATE-W04**: 25,16,9,4,1 and zeros; 98/979; L1 can make exact zeros, L2 shrinks.
- **GATE-W05**: Pipeline fit inside each CV fold; positive F1=2/3, negative F1=352/364=88/91, macro=(2/3+88/91)/2; scale affects distances.
- **GATE-W06**: .375; n=922; each centroid is its assigned-point mean.
- **GATE-W07**: (x>=0).to(x.dtype); 1/sqrt(C); zero_grad, forward, loss, backward, step.
- **GATE-W08**: 16; 2400; set old params requires_grad False and new head trainable, handle BN.
- **GATE-W09**: Reconstruct architecture before load; mask diagonal -inf; 009.
- **GATE-W10**: rank(WWᵀ)≤min dimensions; gradient 2Xᵀ(Xw-y)/N; verify shape and constraints.
- **GATE-W11**: p=0.2; use official solutions or independently checked reasoning only after holdout.
- **GATE-W12**: .75 vs 1.5; consult official sample feedback only after holdout.
- **GATE-W13**: 16; training-fitted encoder handle_unknown; validate correction.
- **GATE-W14**: p>.2 guess, p<.2 blank, p=.2 tie; zero crash and correct shapes.
