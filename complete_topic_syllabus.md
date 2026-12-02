# Complete topic-by-topic USAAIO course map

**Start date:** Nov 24, 2026 (11/24/2026). **Contest:** Feb 19, 2027. **Planning window:** 87 calendar days (~12.4 weeks). **Your budget:** approximately 18 active study hours/week (~224 theoretical hours maximum, not guaranteed availability). This document is the expanded master syllabus and supersedes topic assignments in the old daily calendars. It characterizes **what we plan to teach**, not the contents of unknown future questions; no outline can guarantee every possible contest question.

> **Coverage check:** See `round1_coverage_check.md` for a holdout-safe mapping of the official Round 1 headings. `coverage_audit.md` additionally contains 2026 item-by-item skills and restrictions, which may reveal aspects of the holdout; avoid that portion before attempting the paper. The 2027 sample was not inspected. Duality, seaborn and PCA from scratch are explicitly included.

> **Persistent lesson preference:** `learning_preferences.md` specifies exhaustive, first-principles teaching, derivations, conceptual checks, and careful timing. The present roadmap covers the Round 1 subset, not the entire multi-round syllabus.

## How to use this document

- Work through the 25 numbered topics **in order**. A topic is a full lesson divided into numbered sublessons, each of which can span multiple days. Within a topic, work sequentially unless prior knowledge is demonstrated. A sublesson is **not** automatically a single study session.
- `progress_tracker.csv` has one row per sublesson, one diagnostic row, and separately identified supplementary items. Enter actual cumulative minutes and student notes there, or tell the assistant; the assistant records lesson-specific evidence and next steps while preserving your entries. Never duplicate a multi-topic session’s total minutes across multiple rows.
- Each sublesson below has (1) the concepts to learn and (2) a concrete readiness check. The actual teaching will include definitions, explanations, worked examples, independent exercises, solutions separated from the questions, and checks. Ask: “Teach topic 1, sublesson 1.1. I have 45 active minutes.” You may instead request a complete topic, which we can deliver across numbered parts if needed.
- The readiness checks are learning targets, not official contest requirements. For a typical basic skill, aim for 3 of 4 fresh problems correct without notes and a plain-language explanation; for code, also run a clean test with an edge case. If an item needs more work, revisit it before moving on. Do a short retest roughly 2 and 7 days later, inside normal study time.
- **Time estimates are deliberately not assigned to every bullet.** A title is not enough evidence to predict your pace. For each actual lesson, we will estimate the time for its specific reading, worked problems, independent exercises, checking and corrections. You report actual times; we update future ranges. A 60-minute study block is a budget, not a mastery deadline. If it doesn't fit, continue later.
- The sequence is chronological for learning, not a rigid day-by-day schedule. Logistics (registration and proctor) run in parallel because they have fixed deadlines. If the contest approaches faster than progress, prioritize core items and move optional depth aside; use the triage guide below. Discuss a pacing check at the end of every week.
- Begin with the baseline diagnostic in `exercise_bank.md` Part I (or report your prior math and programming background in chat) so lessons can be calibrated. Unfamiliar or forgotten topics are taught from the beginning without assuming rapid recovery.
- The 2026 paper and 2027 sample remain reserved as unseen holdouts until Topic 24. No official solutions or specific question data appear here. The 2026 paper has a different format from 2027; avoid direct score comparisons.

## Overall dependency map

Logs/algebra → Python basics → vectors → matrices → derivatives → gradients/optimization → probability → NumPy → pandas → evaluation → classical ML → SVD/PCA → PyTorch → networks → CNNs → model modification → submissions → exam strategy and practice. Some topics could be learned in parallel, but this fixed sequence minimizes prerequisites. Spaced review and registration run alongside it.

## Detailed syllabus

### Topic 01 — Exponents and logarithms
**Prerequisites:** None; begin here.  
**Free starting resource:** https://mml-book.github.io/  
**Coverage:** 7 sublessons; session count depends on your actual pace.

**1.1 Powers, signs and fractions**  
- Learn and practice: Review signed numbers, fractions, order of operations, rearranging simple equations, and zero, negative and fractional powers; fill algebra gaps only as they arise.
- Ready to move on when: Correctly evaluate examples including 2⁻³ and explain why the base restrictions matter.

**1.2 Exponent laws**  
- Learn and practice: Multiply and divide powers with the same base and simplify a power of a power.
- Ready to move on when: Explain why exponents add for products and identify an invalid rule for a sum.

**1.3 Logarithms as inverses**  
- Learn and practice: Translate between logₐ(b)=c and aᶜ=b; define e and ln.
- Ready to move on when: Convert several examples in both directions without a calculator.

**1.4 Domain and sign**  
- Learn and practice: Identify valid real logarithm inputs and explain negative logarithm outputs.
- Ready to move on when: Determine domains such as ln(x−2) and evaluate ln(e⁻²).

**1.5 Product, quotient and power rules**  
- Learn and practice: Expand or combine expressions while tracking positivity assumptions.
- Ready to move on when: Use each law and identify why ln(a+b) is not ln a + ln b.

**1.6 Equations and checks**  
- Learn and practice: Solve simple exponential/logarithmic equations, including substitution and domain checks.
- Ready to move on when: Solve a fresh equation with written verification; explain each inverse operation.

**1.7 Retrieval and application**  
- Learn and practice: Apply logs to ML notation and rework diagnostic-style exponential and logarithmic equations after first trying unaided.
- Ready to move on when: Solve at least three of four new basic problems and explain an error.

### Topic 02 — Python fundamentals
**Prerequisites:** Topic 1 helps with examples, but coding starts from zero.  
**Free starting resource:** https://cs50.harvard.edu/python/  
**Coverage:** 10 sublessons; session count depends on your actual pace.

**2.1 Colab and cells**  
- Learn and practice: Create and run a CPU notebook; distinguish code, output, errors and Markdown; format headings, lists, code snippets and mathematical formulas in text cells.
- Ready to move on when: Run a cell, explain how execution order affects state, and render a short Markdown explanation with a formula.

**2.2 Values, types and variables**  
- Learn and practice: Use numbers, strings, booleans, assignment and basic arithmetic.
- Ready to move on when: Predict values and types in small snippets, then check them.

**2.3 Expressions and comparisons**  
- Learn and practice: Use arithmetic, comparisons, and/or/not and operator precedence.
- Ready to move on when: Evaluate a compound condition correctly at a boundary.

**2.4 Functions**  
- Learn and practice: Define parameters, return values, local variables and calls.
- Ready to move on when: Write and test a simple numerical function including a zero input.

**2.5 Conditionals**  
- Learn and practice: Use if/elif/else to implement a piecewise function.
- Ready to move on when: Implement and test both sides and the boundary.

**2.6 Lists and indexing**  
- Learn and practice: Read, slice and update sequences; explain zero-based indices and length.
- Ready to move on when: Identify first and last elements and predict common IndexError cases.

**2.7 Loops and accumulators**  
- Learn and practice: Use for, range, while and running totals; trace index and value separately.
- Ready to move on when: Trace then implement sum and first argmax without built-in max.

**2.8 Dictionaries, sets and tuples**  
- Learn and practice: Count tokens, handle keys and deduplicate with explicit ordering assumptions.
- Ready to move on when: Explain list(set(...)) versus preserving original first-seen order.

**2.9 Errors, modules and files**  
- Learn and practice: Read tracebacks, catch appropriate exceptions, import libraries, read and write simple files.
- Ready to move on when: Fix a reproducible error and round-trip a tiny CSV.

**2.10 Classes and methods**  
- Learn and practice: Explain objects, __init__, self, methods and basic inheritance using a simple scaler.
- Ready to move on when: Implement fit/transform, test state and explain the instance attribute.

### Topic 03 — Vectors and geometry
**Prerequisites:** Basic arithmetic and Python are helpful.  
**Free starting resource:** https://mml-book.github.io/  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**3.1 Vector notation and shapes**  
- Learn and practice: Interpret coordinates, dimensions, row versus column vectors and vector operations.
- Ready to move on when: Add and scale small vectors and report resulting dimensions.

**3.2 Dot products**  
- Learn and practice: Compute coordinatewise products and connect the dot product to angles.
- Ready to move on when: Calculate two dot products and identify an orthogonal pair.

**3.3 Norms and unit vectors**  
- Learn and practice: Compute L1, L2 and infinity norms, including a zero-vector caveat.
- Ready to move on when: Normalize a nonzero vector and confirm the new norm is one.

**3.4 Angles and cosine similarity**  
- Learn and practice: Relate dot products to norms and cosines; address zero vectors.
- Ready to move on when: Compute a cosine similarity and explain the valid range.

**3.5 Projections and residuals**  
- Learn and practice: Project onto unit and nonunit vectors; interpret component and residual.
- Ready to move on when: Compute a fresh projection and check the residual is orthogonal.

**3.6 Half-planes and geometry**  
- Learn and practice: Turn straight-line boundaries into inequalities and test an interior point.
- Ready to move on when: Describe a polygon by inequalities and state boundary conventions.

### Topic 04 — Matrices and linear maps
**Prerequisites:** Topic 3 vector arithmetic.  
**Free starting resource:** https://mml-book.github.io/  
**Coverage:** 7 sublessons; session count depends on your actual pace.

**4.1 Shapes and compatibility**  
- Learn and practice: Interpret matrices and predict result shapes for addition, products and transposes.
- Ready to move on when: Identify valid and invalid products without performing calculations.

**4.2 Matrix-vector multiplication**  
- Learn and practice: Compute row-by-column products and view a matrix as a linear map.
- Ready to move on when: Calculate a small product and reconstruct a map from its action.

**4.3 Matrix-matrix multiplication and transpose**  
- Learn and practice: Compute small products and use the transpose reversal identity.
- Ready to move on when: Check dimensions of (AB)ᵀ=BᵀAᵀ.

**4.4 Linear combinations and span**  
- Learn and practice: Explain columns, span, dependence and basis using small examples.
- Ready to move on when: Exhibit a dependence relation or show independent small vectors.

**4.5 Systems and nullspaces**  
- Learn and practice: Solve small linear systems and interpret a null vector.
- Ready to move on when: Find a nonzero null vector for a singular example.

**4.6 Rank and invertibility**  
- Learn and practice: Connect rank, dimension, nullspace and invertibility for square matrices.
- Ready to move on when: Justify singularity using rank or determinant.

**4.7 Outer products and rank-one sums**  
- Learn and practice: Construct an outer product and relate minimal decomposition length to rank.
- Ready to move on when: Decompose a small rank-two matrix and justify why one term cannot suffice.

### Topic 05 — Derivatives and chain rule
**Prerequisites:** Topic 1 logs and exponents; algebra.  
**Free starting resource:** https://d2l.ai/  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**5.1 Rates of change**  
- Learn and practice: Distinguish average slope from an instantaneous derivative.
- Ready to move on when: Compute an average slope and describe the derivative in words.

**5.2 Derivative notation and basic rules**  
- Learn and practice: Read d/dx, differentiate constants, powers and sums.
- Ready to move on when: Differentiate several polynomials and check signs.

**5.3 Product and quotient rules**  
- Learn and practice: Break products and ratios into parts and apply the rules.
- Ready to move on when: Solve one product and one quotient derivative with explicit substitutions.

**5.4 Chain rule**  
- Learn and practice: Identify inner and outer functions and differentiate compositions.
- Ready to move on when: Solve nested-function examples with the inner derivative shown.

**5.5 Exponential and logarithm derivatives**  
- Learn and practice: Differentiate exp and ln compositions with domain assumptions.
- Ready to move on when: Differentiate ln(1+e^{ax}) for a specified constant.

**5.6 Activation derivatives**  
- Learn and practice: Derive or use sigmoid and tanh derivatives carefully.
- Ready to move on when: Compute a derivative at a simple input and check a limiting behavior.

### Topic 06 — Multivariable calculus and optimization
**Prerequisites:** Topics 3–5.  
**Free starting resource:** https://mml-book.github.io/  
**Coverage:** 7 sublessons; session count depends on your actual pace.

**6.1 Partial derivatives**  
- Learn and practice: Hold other variables constant and compute partials.
- Ready to move on when: Find both partials of a two-variable loss.

**6.2 Gradient and shapes**  
- Learn and practice: Assemble partials into a vector and relate gradient direction to local change.
- Ready to move on when: Give the gradient and its shape for a small function.

**6.3 Jacobians and computational graphs**  
- Learn and practice: Map multiple inputs to outputs and apply the chain rule across nodes.
- Ready to move on when: Calculate a small Jacobian and a two-step chain derivative.

**6.4 Squared-error derivatives**  
- Learn and practice: Derive scalar and vector mean-squared-error gradients with consistent normalization.
- Ready to move on when: Connect a summation formula to Xᵀ(Xw−y) and check dimensions.

**6.5 Gradient descent**  
- Learn and practice: Compute a parameter update; interpret learning rate, sign and overshooting.
- Ready to move on when: Work two hand updates and distinguish descent from ascent.

**6.6 Convexity and regularization basics**  
- Learn and practice: Interpret local/global minima and L1 subgradients at zero.
- Ready to move on when: Explain why zero is a special point for absolute value.

**6.7 Convex optimization and duality**  
- Learn and practice: Understand convex sets and objectives, constrained optimization, Lagrangians, primal versus dual objectives, weak duality and when strong duality can hold; keep assumptions explicit.
- Ready to move on when: Formulate a small constrained convex problem and explain a simple dual lower bound; develop deeper proofs only after foundational optimization is secure.

### Topic 07 — Probability and statistics
**Prerequisites:** Arithmetic and algebra.  
**Free starting resource:** https://www.statlearning.com/  
**Coverage:** 8 sublessons; session count depends on your actual pace.

**7.1 Events and complements**  
- Learn and practice: Define sample space, events, unions and complements.
- Ready to move on when: Calculate an at-least-one probability without double counting.

**7.2 Conditional probability and independence**  
- Learn and practice: Explain P(A|B) and what independence does and does not mean.
- Ready to move on when: Use a small table and test whether two events are independent.

**7.3 Bayes and base rates**  
- Learn and practice: Translate prevalence, sensitivity and false-positive rate into a posterior.
- Ready to move on when: Set up the full denominator and solve a new example.

**7.4 Mean and expectation**  
- Learn and practice: Compute average and expected value; apply linearity.
- Ready to move on when: Find expected value of a small discrete distribution.

**7.5 Variance and standard deviation**  
- Learn and practice: Explain deviations, squared units, population versus sample denominator, and standard deviation.
- Ready to move on when: Calculate population variance and standard deviation for a short list.

**7.6 Z-scores and standardization**  
- Learn and practice: Center and scale using mean and standard deviation; handle zero variance.
- Ready to move on when: Interpret a positive and a negative z-score in context.

**7.7 Variance of sums and covariance**  
- Learn and practice: Apply squared scaling factors; distinguish independent and dependent sums.
- Ready to move on when: Compute Var(aX+bY+c) under independence and explain the covariance term otherwise.

**7.8 Distributions and sampling**  
- Learn and practice: Understand Bernoulli, binomial and Gaussian basics and sampling variability.
- Ready to move on when: Calculate a small binomial probability and describe what a normal model assumes.

### Topic 08 — NumPy and vectorization
**Prerequisites:** Topics 2–4; basic derivatives helpful.  
**Free starting resource:** https://numpy.org/doc/stable/user/absolute_beginners.html  
**Coverage:** 7 sublessons; session count depends on your actual pace.

**8.1 Arrays, dtype and shape**  
- Learn and practice: Create arrays and distinguish dimensions from length and data type.
- Ready to move on when: Construct arrays and predict shape and dtype.

**8.2 Indexing, slicing and masks**  
- Learn and practice: Select entries, rows and subsets; compare views and copies at an introductory level.
- Ready to move on when: Use a mask and check resulting shape.

**8.3 Reshaping and axes**  
- Learn and practice: Use reshape, transpose, axis and keepdims.
- Ready to move on when: Predict reduction shapes before execution.

**8.4 Broadcasting**  
- Learn and practice: Work out compatible dimensions and use new axes.
- Ready to move on when: Predict shapes of pairwise and rowwise operations.

**8.5 Elementwise operations and reductions**  
- Learn and practice: Replace simple loops with operations and sums/means.
- Ready to move on when: Implement row norms and guard zero denominators.

**8.6 Products and constraints**  
- Learn and practice: Compute products and loss gradients with broadcasting and reductions when tasks prohibit loops, @, .T or np.linalg; check each task’s exact constraints.
- Ready to move on when: Match an unrestricted reference on small test arrays without forbidden operations.

**8.7 Debugging and numerical checks**  
- Learn and practice: Use assertions, shape checks, tolerances, and a tiny hand-computed example.
- Ready to move on when: Detect a deliberate shape or axis mistake and fix it.

### Topic 09 — pandas, data preparation and visualization
**Prerequisites:** Topics 2 and 8.  
**Free starting resource:** https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**9.1 Series and DataFrames**  
- Learn and practice: Recognize indexes, columns, dtypes and tabular shapes.
- Ready to move on when: Create a small table and select a named column.

**9.2 CSV and inspection**  
- Learn and practice: Read a CSV, inspect rows/types/missing values, and separate features and labels.
- Ready to move on when: Explain what each selected column represents and report dimensions.

**9.3 Selection and alignment**  
- Learn and practice: Distinguish loc labels, iloc positions, masks and index alignment.
- Ready to move on when: Predict selection results and preserve a non-default test index.

**9.4 Missing values and categories**  
- Learn and practice: Use train-fitted imputation and handle unknown categories safely.
- Ready to move on when: Explain what statistics may and may not be learned from validation data.

**9.5 Grouping, merging and plotting**  
- Learn and practice: Aggregate by group, join on keys and use basic histograms/scatter plots.
- Ready to move on when: Check merge row counts and produce a labeled diagnostic plot.

**9.6 seaborn and visualization practice**  
- Learn and practice: Create a basic distribution plot and labeled scatter/relationship plot with seaborn and matplotlib, identify missing values, legends and misleading scales.
- Ready to move on when: Reproduce two plots from a small DataFrame, label axes and explain what the plots can and cannot show.

### Topic 10 — Learning and evaluation
**Prerequisites:** Topics 7 and 9.  
**Free starting resource:** https://www.statlearning.com/  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**10.1 Supervised and unsupervised learning**  
- Learn and practice: Identify inputs, target labels and common task types.
- Ready to move on when: Classify original scenarios correctly.

**10.2 Data splits and leakage**  
- Learn and practice: Explain training, validation and held-out test roles and preprocessing leakage.
- Ready to move on when: Diagnose leakage in a supplied pipeline.

**10.3 Confusion matrix**  
- Learn and practice: Identify TP, FP, FN and TN with an explicitly named positive class.
- Ready to move on when: Construct a matrix from a short prediction list.

**10.4 Precision, recall and F1**  
- Learn and practice: Calculate each metric and explain tradeoffs and undefined-denominator conventions.
- Ready to move on when: Compute metrics from a fresh matrix and explain a failure case.

**10.5 Macro-F1, accuracy and imbalance**  
- Learn and practice: Differentiate classwise and macro averages from accuracy.
- Ready to move on when: Compute macro-F1 for a binary problem and explain its interpretation.

**10.6 Cross-validation**  
- Learn and practice: Use folds and stratification and distinguish model selection from final testing.
- Ready to move on when: Describe a leakage-free CV procedure.

### Topic 11 — Regression, classification and regularization
**Prerequisites:** Topics 5–7 and 10.  
**Free starting resource:** https://www.statlearning.com/  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**11.1 Linear regression**  
- Learn and practice: Understand predictions, residuals, squared loss and least-squares intuition.
- Ready to move on when: Fit or derive a tiny regression and interpret coefficients.

**11.2 Bias–variance and overfitting**  
- Learn and practice: Explain model complexity, training fit, generalization and limitations of the usual trend.
- Ready to move on when: Compare underfit and overfit examples.

**11.3 Ridge and lasso**  
- Learn and practice: Compare L2 and L1 penalties, coefficient shrinkage, sparsity and scaling.
- Ready to move on when: Explain why L1 can produce exact zeros.

**11.4 Sigmoid, logits and logistic regression**  
- Learn and practice: Translate a score to a binary probability and interpret log-odds.
- Ready to move on when: Compute a simple probability or logit and explain threshold choice.

**11.5 Softmax and cross-entropy**  
- Learn and practice: Normalize class scores and interpret the negative log probability of the correct class.
- Ready to move on when: Compute a small softmax and loss using exact expressions.

**11.6 Optimization and stability**  
- Learn and practice: Connect gradients to fitting, and recognize learning-rate and numerical pitfalls.
- Ready to move on when: Explain a failed optimization run and a plausible fix.

### Topic 12 — k-nearest neighbors and pipelines
**Prerequisites:** Topics 8–11.  
**Free starting resource:** https://www.statlearning.com/  
**Coverage:** 5 sublessons; session count depends on your actual pace.

**12.1 Distance and neighbor voting**  
- Learn and practice: Compute Euclidean distance, compare neighbors and interpret k.
- Ready to move on when: Classify a tiny example and discuss ties.

**12.2 Scaling and dimensionality**  
- Learn and practice: Explain why scale affects distance and why high dimension can be difficult.
- Ready to move on when: Compare neighbors before and after a change of scale.

**12.3 Leakage-free pipelines**  
- Learn and practice: Build preprocessing and kNN as a single scikit-learn pipeline.
- Ready to move on when: Demonstrate that fit occurs inside each training fold.

**12.4 Stratified validation and tuning**  
- Learn and practice: Choose k and other preprocessing options on training folds with a stated metric.
- Ready to move on when: Record fold scores without consulting the final test set.

**12.5 Prediction interface and error analysis**  
- Learn and practice: Return labels in the required format and preserve row order/index as required.
- Ready to move on when: Test lengths, indexes, unseen inputs and clean execution.

### Topic 13 — Other classical machine learning
**Prerequisites:** Topics 7 and 10–12.  
**Free starting resource:** https://www.statlearning.com/  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**13.1 Decision trees**  
- Learn and practice: Compute a simple split and interpret Gini impurity or entropy.
- Ready to move on when: Choose between small candidate splits using stated data.

**13.2 Bagging and random forests**  
- Learn and practice: Explain bootstrap averaging and feature randomness.
- Ready to move on when: Describe how averaging can reduce variance.

**13.3 Boosting**  
- Learn and practice: Explain sequentially adding models to reduce a loss.
- Ready to move on when: Contrast boosting with independent bagging.

**13.4 SVM and hinge loss**  
- Learn and practice: Understand margins, misclassification penalties and soft-margin intuition.
- Ready to move on when: Compute hinge loss on a small signed example.

**13.5 Kernel intuition and PSD**  
- Learn and practice: Explain a kernel as a similarity/inner-product construction and basic PSD tests.
- Ready to move on when: Verify a simple linear kernel is PSD; deeper proofs are stretch.

**13.6 Clustering with k-means**  
- Learn and practice: Write the clustering objective and alternate assignment and centroid updates.
- Ready to move on when: Perform one update on a tiny set and state sensitivity to initialization.

### Topic 14 — Eigenvalues, SVD and dimensionality reduction
**Prerequisites:** Topic 4 matrix operations and topic 8 arrays.  
**Free starting resource:** https://mml-book.github.io/  
**Coverage:** 8 sublessons; session count depends on your actual pace.

**14.1 Eigenvalues and eigenvectors**  
- Learn and practice: Solve a small eigenvalue problem and interpret invariant directions.
- Ready to move on when: Check Av=λv for a small example.

**14.2 Symmetric and PSD matrices**  
- Learn and practice: Use symmetry and quadratic forms; identify zero and negative eigenvalues.
- Ready to move on when: Prove a simple Gram matrix is PSD.

**14.3 SVD and shapes**  
- Learn and practice: Explain U, singular values and Vᵀ for rectangular matrices and track dimensions.
- Ready to move on when: Reconstruct a small matrix or verify factor shapes.

**14.4 Gram matrices, rank and spectra**  
- Learn and practice: Relate WᵀW and WWᵀ to singular values and rank.
- Ready to move on when: Determine nonzero eigenvalues and rank bounds from a small singular spectrum.

**14.5 Frobenius norm and low rank**  
- Learn and practice: Connect the squared Frobenius norm of a Gram matrix and optimal rank-r approximation error to singular-value/eigenvalue tails; derive the relationship instead of only memorizing it.
- Ready to move on when: Calculate a relative low-rank error and explain what was retained.

**14.6 PCA**  
- Learn and practice: Center data and connect principal directions to covariance eigenvectors or SVD.
- Ready to move on when: Explain explained-variance ratio and fit PCA on training data only.

**14.7 Nonlinear embedding overview**  
- Learn and practice: Distinguish PCA from neighborhood-focused UMAP/t-SNE without assuming exact global preservation.
- Ready to move on when: Explain one use and limitation of each family.

**14.8 PCA from scratch**  
- Learn and practice: Implement a small NumPy PCA class using training-set centering and a covariance eigendecomposition or SVD; fit once, then transform new data without leakage.
- Ready to move on when: Verify transformed shape and explained variance on a toy dataset and compare to a trusted reference, allowing equivalent sign flips.

### Topic 15 — Generalization and probability bounds
**Prerequisites:** Topics 7 and 10.  
**Free starting resource:** https://www.statlearning.com/  
**Coverage:** 4 sublessons; session count depends on your actual pace.

**15.1 Empirical and population risk**  
- Learn and practice: Distinguish observed training error from expected future error.
- Ready to move on when: Explain why low training loss does not imply generalization.

**15.2 Sampling variability**  
- Learn and practice: Connect more samples and repeated evaluation to uncertainty.
- Ready to move on when: Explain why one validation result can be noisy.

**15.3 Hoeffding bound**  
- Learn and practice: Interpret assumptions and solve a simple bound for sample size.
- Ready to move on when: Rearrange the stated inequality correctly; explain its limitations.

**15.4 Model selection and uncertainty**  
- Learn and practice: Recognize multiple comparisons and tuning to a holdout.
- Ready to move on when: Design a clean selection-and-test workflow.

### Topic 16 — PyTorch foundations
**Prerequisites:** Topics 2, 6 and 8.  
**Free starting resource:** https://docs.pytorch.org/tutorials/beginner/basics/intro.html  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**16.1 Tensors on CPU**  
- Learn and practice: Create tensors, inspect dtype/device and predict shapes.
- Ready to move on when: Run shape, indexing and reduction tests on CPU.

**16.2 NumPy bridge**  
- Learn and practice: Convert between tensors and NumPy while considering shared memory and gradients.
- Ready to move on when: Demonstrate a conversion and note when data may be shared.

**16.3 Autograd**  
- Learn and practice: Understand requires_grad, computation graphs, backward and gradient accumulation.
- Ready to move on when: Differentiate a simple scalar and zero gradients correctly.

**16.4 Detach and no_grad**  
- Learn and practice: Distinguish inference mode from turning off recording or detaching a tensor.
- Ready to move on when: Explain and test each behavior.

**16.5 Modules, parameters and buffers**  
- Learn and practice: Implement a small nn.Module and distinguish trainable parameters from buffers.
- Ready to move on when: Inspect named parameters and run a forward pass.

**16.6 Custom activations**  
- Learn and practice: Implement an explicit threshold/ReLU and test boundary and dtype behavior.
- Ready to move on when: Run tests including negative, zero and positive inputs.

### Topic 17 — Neural-network fundamentals
**Prerequisites:** Topics 5–6 and 16.  
**Free starting resource:** https://d2l.ai/  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**17.1 Affine layers**  
- Learn and practice: Interpret weights, bias, batch dimensions and shape conventions.
- Ready to move on when: Compute a tiny forward pass and parameter count.

**17.2 Activation and composition**  
- Learn and practice: Connect nonlinear activations to multilayer functions.
- Ready to move on when: Trace a two-layer network on one input.

**17.3 Backpropagation by hand**  
- Learn and practice: Apply chain rule backward through a small network.
- Ready to move on when: Calculate derivatives and compare with autograd on CPU.

**17.4 Loss functions and logits**  
- Learn and practice: Distinguish MSE, binary logits loss and multiclass cross-entropy.
- Ready to move on when: Select appropriate input shapes and avoid duplicate sigmoid/softmax.

**17.5 Initialization**  
- Learn and practice: Derive a variance-preserving rule under stated independence assumptions; understand Xavier/He intuition.
- Ready to move on when: Calculate an example and name the assumptions.

**17.6 Fixed geometric networks**  
- Learn and practice: Translate half-plane tests into fixed threshold layers and combine them.
- Ready to move on when: Test interior, exterior and boundary points of a simple polygon.

### Topic 18 — Training and regularization
**Prerequisites:** Topics 10–12 and 16–17.  
**Free starting resource:** https://docs.pytorch.org/tutorials/beginner/basics/intro.html  
**Coverage:** 5 sublessons; session count depends on your actual pace.

**18.1 Dataset and DataLoader**  
- Learn and practice: Package features/labels and inspect batch shapes.
- Ready to move on when: Iterate one CPU batch and explain shuffling.

**18.2 Training loop**  
- Learn and practice: Implement zero_grad, forward, loss, backward and optimizer step.
- Ready to move on when: Train a tiny model and confirm parameters change.

**18.3 Evaluation loop**  
- Learn and practice: Switch modes, disable gradient tracking and aggregate predictions correctly.
- Ready to move on when: Explain model.train versus model.eval and test both.

**18.4 Optimizers**  
- Learn and practice: Understand learning rate, momentum, Adam and common failure symptoms.
- Ready to move on when: Compare two settings on a small reproducible task.

**18.5 Regularization layers**  
- Learn and practice: Explain weight decay, dropout and batch normalization train/eval differences.
- Ready to move on when: Inspect behavior and distinguish trainable weights from running statistics.

### Topic 19 — Convolutional neural networks
**Prerequisites:** Topics 3–4 and 16–18.  
**Free starting resource:** https://d2l.ai/  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**19.1 Convolution as cross-correlation**  
- Learn and practice: Work a small kernel over an image; explain channels and filters.
- Ready to move on when: Compute one output cell by hand.

**19.2 Stride, padding and dilation**  
- Learn and practice: Use output-size formulas, including rounding and odd input dimensions.
- Ready to move on when: Calculate shape on two examples and verify with PyTorch.

**19.3 Parameters and groups**  
- Learn and practice: Count convolution and batch-normalization parameters with and without bias.
- Ready to move on when: Match a hand count to named model parameters.

**19.4 Pooling and receptive fields**  
- Learn and practice: Understand max/average/global pooling and spatial reduction.
- Ready to move on when: Calculate pooling output and describe a receptive field qualitatively.

**19.5 Feature hierarchies**  
- Learn and practice: Interpret early versus deeper CNN features without overclaiming.
- Ready to move on when: Explain why spatial detail and abstraction can change with depth.

**19.6 Residual connections**  
- Learn and practice: Understand skip addition and projection when shapes differ.
- Ready to move on when: Design a compatible downsampling skip and check dimensions.

### Topic 20 — Pretrained models and modification
**Prerequisites:** Topics 16, 18 and 19.  
**Free starting resource:** https://docs.pytorch.org/tutorials/  
**Coverage:** 5 sublessons; session count depends on your actual pace.

**20.1 Inspect model structure**  
- Learn and practice: Read module names, nested blocks and parameter flags.
- Ready to move on when: Print a model structure and find the classification head.

**20.2 Trace intermediate shapes**  
- Learn and practice: Use small hooks or sequential execution to record shapes, as permitted.
- Ready to move on when: Predict and verify one intermediate tensor shape.

**20.3 Parameter counting**  
- Learn and practice: Count learnable values and manually count a convolution when an API is prohibited.
- Ready to move on when: Cross-check manual formulas with an unrestricted reference.

**20.4 Freeze and replace head**  
- Learn and practice: Truncate a backbone at a specified intermediate block, freeze parameters, build a new output head and reason about batchnorm state.
- Ready to move on when: Verify trainable flags, forward shape and eval/train behavior.

**20.5 Offline and CPU assumptions**  
- Learn and practice: Understand pretrained weight availability and avoid assuming downloads succeed.
- Ready to move on when: Run a CPU architecture test without downloading weights when necessary.

### Topic 21 — Embeddings and numerical linear algebra in code
**Prerequisites:** Topics 8, 14 and 16.  
**Free starting resource:** https://numpy.org/doc/stable/user/absolute_beginners.html  
**Coverage:** 5 sublessons; session count depends on your actual pace.

**21.1 Tokens and embedding arrays**  
- Learn and practice: Deduplicate tokens and assemble vectors with explicit ordering.
- Ready to move on when: Build a tiny toy embedding matrix with matched labels.

**21.2 Row normalization**  
- Learn and practice: Normalize nonzero vectors and choose safe zero-vector behavior.
- Ready to move on when: Test shapes and zero handling without forbidden operations.

**21.3 Similarity and nearest neighbors**  
- Learn and practice: Build cosine similarities and exclude self-matches.
- Ready to move on when: Create a token-to-neighbor mapping and test ties.

**21.4 Rank, SVD and Gram matrices**  
- Learn and practice: Translate SVD and spectral-decomposition identities into available NumPy operations, track full versus reduced factor shapes and include zero-eigenvalue cases.
- Ready to move on when: Compare a small decomposition and reconstruction numerically.

**21.5 Constraint-aware implementations**  
- Learn and practice: Read restrictions about imports, loops, transpose, @ and linalg literally.
- Ready to move on when: Inspect code for compliance and compare output to a reference.

### Topic 22 — End-to-end inference and submission
**Prerequisites:** Topics 9, 12, 16 and 18.  
**Free starting resource:** https://www.usaaio.org/usa-na-aio/2027  
**Coverage:** 6 sublessons; session count depends on your actual pace.

**22.1 Read the task contract**  
- Learn and practice: Identify permitted packages, model constraints, shapes, return type and required artifacts.
- Ready to move on when: Write an interface checklist before coding.

**22.2 Baseline and validation**  
- Learn and practice: Create a working model first and evaluate only with permitted metrics.
- Ready to move on when: Produce a simple baseline without test leakage.

**22.3 Training and inference separation**  
- Learn and practice: Persist required architecture, preprocessing and learned weights when instructions require them.
- Ready to move on when: Recreate inference without relying on unrecorded notebook state.

**22.4 Save/load on CPU**  
- Learn and practice: Save and reconstruct artifacts using current official permitted instructions.
- Ready to move on when: Reload in a fresh runtime with CPU mapping and compare predictions.

**22.5 Clean-run and artifact tests**  
- Learn and practice: Restart, run all, test paths, dependencies, output shape and requested files.
- Ready to move on when: Demonstrate a zero-crash run with representative input.

**22.6 Documentation and handoff**  
- Learn and practice: Write a concise approach, decisions, validation and limitations when requested.
- Ready to move on when: Check that filenames and packaging follow the live task rather than a fixed guess.

### Topic 23 — Contest strategy
**Prerequisites:** Core topics practiced; current official 2027 rules.  
**Free starting resource:** https://www.usaaio.org/usa-na-aio/2027  
**Coverage:** 5 sublessons; session count depends on your actual pace.

**23.1 Part 1 scoring and EV**  
- Learn and practice: Compare 7.5p for an answer with 1.5 for blank; treat equal EV honestly.
- Ready to move on when: Explain the 20% threshold and why a random five-choice guess ties blank.

**23.2 Three-digit answers**  
- Learn and practice: Format integers from 000 through 999 and check arithmetic.
- Ready to move on when: Convert examples such as 7 and 99 to exactly three digits.

**23.3 Pacing and triage**  
- Learn and practice: Use passes to bank solvable questions and reserve review time.
- Ready to move on when: Record decisions, timing and confidence on a practice set.

**23.4 Part 2 restrictions and testing**  
- Learn and practice: Read each task’s instructions and test before submitting.
- Ready to move on when: Identify forbidden operations and show a compliant clean run.

**23.5 Lockdown and monitoring**  
- Learn and practice: Follow app, proctor, CPU and recording rules from the official site.
- Ready to move on when: Explain the process for a temporary lock and identify prohibited aids.

### Topic 24 — Official holdout practice and repair
**Prerequisites:** As much core content as feasible before the exam.  
**Free starting resource:** https://contest.usaaio.org/practice  
**Coverage:** 5 sublessons; session count depends on your actual pace.

**24.1 Holdout 1: 2026 paper**  
- Learn and practice: Attempt the attached paper (`uploads/usaaio-2026-round-1-problems.pdf`) as an unseen timed holdout, recording timing and respecting the paper’s instructions.
- Ready to move on when: Log performance and restrictions; do not compare the older format directly with 2027.

**24.2 Holdout 2: 2027 sample**  
- Learn and practice: Access the official sample only when ready and follow the practice portal instructions.
- Ready to move on when: Record its actual content/length, timing and interface without assuming full exam equivalence.

**24.3 Post-mortem**  
- Learn and practice: Classify mistakes as conceptual, calculation, coding, constraint, time or logistics.
- Ready to move on when: Choose targeted repairs based on observed errors.

**24.4 Cold retests**  
- Learn and practice: Re-solve missed concepts with changed numbers and spaced retrieval.
- Ready to move on when: Demonstrate a corrected solution without looking at the answer.

**24.5 Mock interpretation**  
- Learn and practice: Distinguish unseen tasks from repeated drills and mock scores from forecasts.
- Ready to move on when: Avoid treating reused custom questions as independent evidence.

### Topic 25 — Final review and taper
**Prerequisites:** Topic 23 and attempted practice where feasible.  
**Free starting resource:** https://www.usaaio.org/usa-na-aio/2027  
**Coverage:** 5 sublessons; session count depends on your actual pace.

**25.1 Personal error review**  
- Learn and practice: Identify your recurring mistakes and write concise corrective reminders.
- Ready to move on when: Re-solve a selection without notes.

**25.2 Submission dress rehearsal**  
- Learn and practice: Test the current required notebook/model interfaces and CPU clean run.
- Ready to move on when: Check all required files, exact names and fresh-runtime behavior.

**25.3 Monitoring and site setup**  
- Learn and practice: Confirm single monitor, Lateran, OBS full display and face, proctor and site.
- Ready to move on when: Play back a test recording and verify network/sign-in.

**25.4 Exam-day procedure**  
- Learn and practice: Rehearse Pacific-time start windows, permitted materials and scratch-paper rules.
- Ready to move on when: Explain what to do before each part and when to submit.

**25.5 Recovery and supplementary upload**  
- Learn and practice: Protect sleep, verify recording links and submit all required URLs by deadline.
- Ready to move on when: Verify accessible links and receipt before the official cutoff.

## Pacing and prioritization

- **Core first:** foundations in 1–12; basic coverage of the named model families in 13 (including trees, ensembles, SVM and k-means); eigenvalues/SVD/PCA in 14; basic Hoeffding and its assumptions in 15.3; PyTorch, neural networks and CNN basics in 16–20; and execution/strategy in 22–25. Topic 21 supports array and embedding practice. If time is tight, compress extra depth and optional examples rather than omitting whole named Round 1 syllabus areas.
- **Stretch if time allows:** sophisticated kernel proofs, deep theory behind generalization bounds, tricky architecture surgery and extra optional tuning. Do not spend weeks on a proof while skipping a working prediction pipeline or essential CPU practice.
- **Interleave practice near exam day:** the sequence is a teaching order, not a reason to wait until every item is mastered before trying timed work or setup rehearsals. If still in earlier topics near January, schedule limited practice and logistics alongside foundational work, then return to the next core topic. Keep the 2027 sample and the 2026 holdout material unexposed until their attempts.
- **Progress check:** weekly, record the topics/sublessons completed, actual hours, independent-problem accuracy, code tests and biggest error. Then choose the next lessons based on prerequisites and remaining time. A 3-of-4 rule is a practical signal, not a guarantee of mastery; repeated failure means slow down or try a different explanation.

## Critical dates and rules

- **Nov 24, 2026 (11/24/2026 — Start):** begin baseline diagnostic (`DIAG-BASELINE`) or Topic 1; contact eligible proctor sites and investigate registration/fee waiver. The fee is $50 unless a financial-hardship waiver is granted; site charges, if any, must be confirmed.
- **Jan 15, 2027:** internal target to verify registration and proctor confirmation, not an official deadline.
- **Jan 30, 2027:** target date for the official 2027 practice portal sample holdout once core topics and contest login are ready.
- **Jan 31, 2027, 8:59 p.m. Pacific:** official registration deadline (11:59 p.m. Eastern).
- **Feb 19, 2027:** Part 1 start window 9:00–9:15 a.m. Pacific, 60 minutes, closes 10:15; Part 2 start window 10:30–10:45, 75 minutes, closes noon. Onsite proctoring and required monitoring apply. Verify the [current official rules](https://www.usaaio.org/usa-na-aio/2027) before the event.
- **Feb 20, 2027, 8:59 p.m. Pacific:** supplementary-document deadline; submit required accessible recording/document URLs earlier if possible.

## First action

This workspace is reset for a new learner starting **Nov 24, 2026 (11/24/2026)**, with **87 calendar days (~12.4 weeks)** until Round 1 on **Feb 19, 2027**. Start by taking the closed-book baseline diagnostic (`DIAG-BASELINE`, questions in `exercise_bank.md` Part I) or sharing your math and programming background in chat so **Topic 01: Exponents and logarithms (1.1–1.7)** can be calibrated and delivered. Work at your own pace and report difficulties and approximate time when convenient; the tutor updates `progress_tracker.csv` and adapts each lesson from that evidence.
