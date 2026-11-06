# JD Concepts

## Supervised and Unsupervised Learning

Longer background on each kind of learning: [Learning Techniques](<../../../../AI/Machine Learning.md#learning-techniques>).

### Kinds of learning

Every ML model learns a function from data. The kinds of learning differ in what signal the data gives the model:

- Supervised: every example comes with the correct answer. Example: a past Turfco quote (price, service, lot size) and whether it was booked.
- Unsupervised: only inputs, no answers. Example: Santander customers (age, tenure, income, products) with no "segment" column.
- Self-supervised: no human labels; the answer is hidden inside the input itself. Example: hide "sat" in "The cat sat on the mat" and predict it. LLMs and embedding models are pretrained this way (see [NLP, GenAI and LLMs](#nlp-genai-and-llms)).
- Reinforcement learning: an agent acts, receives rewards, and learns a policy that maximizes total reward. Not used in my work; recognize it only.

The fill-in-the-blank task is called a cloze question, or cloze test (pronounced "close"). In ML, training a model to fill in hidden words is masked language modeling, which is how BERT is pretrained: "The [MASK] sat on the mat."

The kind of learning decides what loss you can compute in training, how you can evaluate, and which questions the model can answer. With labels you can measure exactly how wrong the model is. Without labels you can't, so you need other ways to judge the result.

### Supervised learning

#### Data

Each row is a pair (x, y):

- x, the feature vector: price $180, service "aeration", lot size 6,000 sq ft.
- y, the target or label: booked = 1.

Labels come from:

1. Historical outcomes: booked or not, which product a customer added next month, whether a control ended up with a gap.
2. Human annotation: the age-banded safety labels for Granite Guardian.
3. Measurements: the actual number of jobs in a week.

Labels are usually the expensive part, which is the main reason to fall back on unsupervised methods.

#### Training, start to end

1. Split: train, validation and test sets. The test set stays untouched until the end.
2. Predict: the model turns x into a prediction ŷ using its current parameters.
3. Measure error: a loss function compares ŷ with y and returns one number for how wrong the model is.
4. Update: the training algorithm changes the parameters to lower the loss. Linear models and neural nets use gradient descent (see [Optimization](#optimization)), trees pick splits greedily, and gradient boosting adds trees that fix the remaining error (see [Predictive Modeling](#predictive-modeling)).
5. Repeat: until the loss stops improving.
6. Tune: use the validation set to pick hyperparameters (tree depth, learning rate) and decision thresholds.
7. Final check: score the test set once with the evaluation metric. That is the number you report.

The goal is generalization: doing well on data the model has never seen.

- Overfitting: the model memorizes training noise. Example: a very deep tree with near-perfect training accuracy and poor test accuracy.
- Underfitting: the model is too simple for the pattern. Example: a straight line fitted to a seasonal curve.

Regularization, early stopping and more data push back against overfitting.

#### Time-based splits

If rows are ordered in time, a random split leaks the future into training, e.g. training on June and testing on May. Scores look good and the model fails in production. A time-based split trains on earlier periods and tests on later ones. Used in the Santander recommender ("MAP@7 on a time-based split") and the Turfco demand forecast.

#### Classification

The model predicts a class.

- Binary: two classes. Example: safe or unsafe message.
- Multiclass: exactly one of several. Example: which of 7 harm categories.
- Multilabel: several can be true at once. Example: a message flagged both "violence" and "self-harm".

Most classifiers output a probability, e.g. P(unsafe) = 0.73. A threshold turns it into a decision: flag if P > 0.5. The default 0.5 is often wrong for the business. Raising it gives fewer false alarms and more misses; lowering it does the opposite. That trade-off is the Granite Guardian bullet: sweeping the per-category P(yes) threshold on a dev split cut misses from 13.9% to 8.1% at under 5% false alarms.

Training loss: cross-entropy (log loss). For one binary example it is −[y·log(p) + (1−y)·log(1−p)]. It punishes confident wrong answers heavily: y = 1 with p = 0.01 gives a loss of about 4.6, while p = 0.9 gives about 0.1.

Evaluation metrics (more in [Model Evaluation](#model-evaluation)):

- Accuracy: fraction correct. Misleading under class imbalance: with 1% fraud, always predicting "not fraud" scores 99%.
- Precision: of the items flagged, how many were truly positive.
- Recall: of the true positives, how many were flagged. Misses are 1 − recall.
- F1: the harmonic mean of precision and recall.
- AUC: the probability that a random positive scores higher than a random negative. Threshold-independent; 0.5 is random. The gap-risk classifier went from 0.84 to 0.88.

#### Regression

The model predicts a number, e.g. next week's aeration jobs = 140.

- Losses: MSE (mean squared error) punishes big misses hard; MAE (mean absolute error) treats every unit of error the same.
- Metrics: MAE, RMSE, R², MAPE.
- MAPE (mean absolute percentage error) = average of |actual − predicted| / |actual| × 100. Example: actual 100 jobs, predicted 88, so 12% error that week. Turfco demand reached 12% MAPE. Easy for business people to read ("off by about 12%"), but it blows up when actual values are near zero, such as quiet winter weeks.

#### Ranking

Some problems need an ordering, e.g. which of 24 products a customer is most likely to add. A learning-to-rank model trains on labels like "added this product next month = 1" and is scored with ranking metrics such as MAP@7, which checks whether the right products appear near the top of a 7-item list. That is the Santander LightGBM ranker (see [Recommender Systems](#recommender-systems)).

$y - \hat{y}$ is the error. MSE squares each error and averages them:

$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

In a tree node, $\hat{y}$ is the node's mean $\bar{y}$, so:

$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \bar{y})^2$$

#### Common algorithms

- Linear and logistic regression: fast and interpretable; only linear relationships unless you engineer features.
- Decision trees: split on feature thresholds; easy to read; overfit alone.
- Random forests: many trees on random subsets, averaged; robust.
- Gradient boosting (LightGBM, XGBoost): trees built one after another to fix earlier errors; usually strongest on tabular data.
- Neural networks: best for images, text, audio and graphs (Granite Guardian, GraphSAGE); usually not best for small tabular data.

Trees and boosting are explained in [Predictive Modeling](#predictive-modeling).

### Unsupervised learning

#### Data and uses

Only x, no y. The algorithm looks for structure in how the inputs are distributed. With no correct answer to compare against, no single loss says the result is right: evaluation relies on internal measures, stability and business usefulness, and a person has to interpret the output.

Why use it:

1. No labels: nobody has tagged customers with segments.
2. Exploration: see what groups or patterns exist before building anything.
3. Feature creation: a cluster ID or reduced dimensions become inputs to a supervised model.
4. Anomaly detection: flag unusual records when there are few or no confirmed bad examples. Relevant for banking, since new fraud patterns have no labels yet.

Main tasks:

1. Clustering: group similar samples, e.g. customer segmentation.
2. Dimensionality reduction: compress many features into a few that keep most of the information, e.g. 27 features squeezed into 2 for a plot.
3. Anomaly detection: score how unusual each sample is, e.g. a transaction far from every normal pattern.

#### Clustering

Clustering groups samples so that samples in the same cluster are close (low intra-cluster distance) and samples in different clusters are far apart (high inter-cluster distance).

"Close" needs a distance measure:

- Euclidean distance: straight-line distance in feature space. K-means uses it.
- Cosine similarity: the angle between two vectors, ignoring their length. Used for text embeddings in RAG.

Cluster IDs (0, 1, 2…) have no built-in meaning. After clustering you profile each cluster and name it.

#### K-means, start to end

1. Choose k: the number of clusters, e.g. 6.
2. Initialize: place k starting centroids (a centroid is the mean point of a cluster). The default, k-means++, picks the first at random and each next one with probability proportional to its squared distance from the nearest centroid already chosen, so the starting points are spread out.
3. Assign: give each sample to its nearest centroid by Euclidean distance.
4. Update: move each centroid to the mean of its assigned samples.
5. Repeat: alternate 3 and 4 until assignments stop changing or centroids barely move.
6. Restart: run several times from different starts (`n_init`) and keep the run with the lowest inertia.

Objective: inertia, or WCSS (within-cluster sum of squares), the sum of squared distances from each point to its own centroid. The assign and update steps can only lower it, so the algorithm always converges, but to a local minimum, which is why restarts help.

Cost: about n × k × d operations per iteration (n samples, k clusters, d features). For 950K customers × 6 clusters × a few features this is cheap, which is why k-means suits large data. MiniBatchKMeans scales further.

Assumptions and failure modes:

- k must be picked in advance.
- Clusters should be compact, roughly round and of similar size. Long, curved or nested shapes fail.
- Numeric features only. Categoricals need one-hot encoding or a variant like k-prototypes.
- Sensitive to feature scale, because distance mixes all features.
- Sensitive to outliers: a centroid is a mean, so one $10M income pulls it.
- Every point is forced into a cluster, even one that belongs nowhere.

#### Statistics behind scaling and PCA

These build on each other. Example: ages 20, 30, 40, 50, 60.

1. Mean: the center.

   ```
   mean = Σx / n = 200 / 5 = 40
   ```

2. Deviations: how far each value is from the mean.

   ```
   x:          20   30   40   50   60
   x − mean:  −20  −10    0  +10  +20
   ```

3. Variance: the average squared deviation, which measures spread.

   ```
   variance = Σ(x − mean)² / n = (400 + 100 + 0 + 100 + 400) / 5 = 200
   ```

   Deviations are squared so negatives don't cancel positives. The result is in squared units (years²).

4. Standard deviation (std): the square root of the variance, back in the original units.

   ```
   std = √200 ≈ 14.1 years
   ```

   Values typically sit about 14 years from the mean.

5. Covariance: whether two features move together.

   ```
   cov(x, y) = Σ(x − mean_x)(y − mean_y) / n

   age dev:                −20  −10   0  +10  +20
   income dev (in K):      −10   −5   0   +5  +10
   age dev × income dev:   200   50   0   50  200   → cov = 500 / 5 = 100
   ```

   - Positive: both above (or both below) average together.
   - Negative: one is above average when the other is below.
   - About 0: no linear relationship.

   Covariance depends on the units, so its size is hard to read.

6. Correlation: covariance divided by both standard deviations.

   ```
   corr = cov / (std_x · std_y)   → always between −1 and +1
   ```

   Here std_income = √50 ≈ 7.07, so corr = 100 / (14.1 × 7.07) ≈ +1, because income rises perfectly with age.

Variance is the covariance of a feature with itself. PCA uses the covariance matrix, which holds the covariance of every pair of features.

#### Preprocessing for k-means

Scaling. Two customers aged 25 and 60 (difference 35) with incomes $50K and $150K (difference 100,000): the squared distance is 35² + 100,000², so age contributes almost nothing and the clusters become income bands. Scaling gives every feature comparable influence.

- Standardization (`StandardScaler`): z = (x − mean) / std, giving each feature mean 0 and std 1. With the ages above, z = (x − 40) / 14.1 gives −1.41, −0.71, 0, 0.71, 1.41. Every feature is now measured in "standard deviations from its own mean", so z = 1 means one typical spread above average whether the feature is age or income. That is what makes features comparable.
- Min-max scaling: (x − min) / (max − min). It only maps each feature onto the 0–1 range; it does not give mean 0 or std 1. One extreme value squeezes everything else into a narrow band, so handle outliers first.

Outliers and skew. Bank income has a long right tail.

- `log(income)` compresses the tail: $1M vs $100K becomes a gap of about 2.3 instead of 900,000.
- Clipping at a high percentile, e.g. the 99th, is the other common fix.
- First check whether an extreme value is a data error or a real rare customer.

Feature choice and weight. 24 binary product flags next to 3 numeric features make up 24 of 27 dimensions and dominate the distance. Alternatives: the number of products held, a few grouped flags (has loan, has investment product), or deliberate reweighting.

#### Choosing k

- Elbow method: plot inertia against k. Inertia always falls as k grows (it is 0 at k = n), so look for the bend where extra clusters stop helping much.
- Silhouette score: for each point, a = average distance to points in its own cluster and b = average distance to points in the nearest other cluster; s = (b − a) / max(a, b), from −1 to 1. Near 1 is well placed, near 0 is on a boundary, negative is probably in the wrong cluster. Average over all points and prefer the k with a high average. It costs about n² to compute, so on 950K customers score a random sample.
- Stability: rerun with different seeds or subsamples. If clusters change a lot, the data doesn't support that k.
- Business usefulness: can a team act on 6 profiles? Twenty segments may score well and still be unusable.

In practice these are combined, e.g. elbow and silhouette point to 5–7, and 6 gives distinct, nameable profiles.

#### Interpreting clusters

Compute each cluster's mean or median age, tenure, income and number of products, then name it from that profile, e.g. "young, new, single-product" or "older, long-tenure, high-income, multi-product". This turns cluster IDs into something a bank can use, such as targeted offers or a per-segment baseline for a recommender.

#### Other clustering methods

- Hierarchical (agglomerative): start with every point as its own cluster and repeatedly merge the closest pair. The result is a dendrogram you can cut at any level, so k isn't needed up front. It needs a pairwise distance matrix of about n² entries; for 950K customers that is about 9 × 10¹¹, so it is infeasible at that scale.
- DBSCAN: groups points in dense regions using `eps` (neighborhood radius) and `min_samples` (neighbors needed to be a core point). Core points and their neighbors form clusters; isolated points are labeled noise instead of being forced into a cluster. It finds arbitrary shapes and needs no k, but struggles when clusters differ in density and in high dimensions, and noise labels are hard to turn into business segments.
- Gaussian mixture models (GMM): soft clustering. Each sample gets a probability for every cluster (e.g. 70% A, 30% B), and clusters can be elliptical. Useful when segments overlap.

#### Judging a clustering

1. Internal: silhouette score, Davies–Bouldin index (lower is better), inertia.
2. Stability: do the clusters hold up across seeds and subsamples?
3. Business: do segments behave differently on something you care about, e.g. product adoption rate? Often the most convincing evidence in an interview.

#### Dimensionality reduction: PCA

PCA (principal component analysis) replaces many correlated features with a few new ones that keep most of the spread. It works on the covariance matrix (see [Statistics behind scaling and PCA](#statistics-behind-scaling-and-pca)).

1. Standardize: so units don't dominate.
2. Build the covariance matrix: the covariance of every pair of features. Features that rise and fall together have large covariance.
3. Compute eigenvectors and eigenvalues: each eigenvector is a direction, a weighted combination of the features such as PC1 = 0.45·age + 0.44·tenure + 0.45·income + …. Its eigenvalue is how much of the data's variance lies along that direction.
4. Keep the top few: PC1 captures the biggest shared trend, and PC2 the biggest remaining trend that's uncorrelated with PC1. Often 2–3 components keep about 80–90% of the variance, which you can check with `explained_variance_ratio_`.
5. Project: each row's features are replaced by its scores on those few components.

For the covariance matrix:

- The eigenvectors are the axes along which the data cloud spreads, pointing in the directions of its elongation.
- Each eigenvalue is the variance of the data along that axis: the mean squared deviation from the average, measured along that one direction.

2-D example (standardized age and income, strongly correlated):

```
income
  │        • •
  │      • • •        PC1 ↗ long axis:  variance 1.8
  │    • • •          PC2 ↖ short axis: variance 0.2
  │  • •
  └──────────── age
```

What "80–90% of variance" means:

- Total variance = the sum of each feature's variance = the sum of all eigenvalues. After standardization each feature's variance is 1, so 5 features have a total of 5.
- Explained variance of a component = its eigenvalue ÷ the total.

```
eigenvalues: 3.0, 1.2, 0.4, 0.3, 0.1   (total 5.0)
PC1:        3.0 / 5 = 60%
PC1 + PC2:  4.2 / 5 = 84%   ← 2 components keep 84% of the spread
```

Keeping 2 components means the 2 new numbers per row preserve 84% of how the rows differ from each other. The remaining 16% of the spread, along the short axes, is thrown away.

Uses: plotting clusters in 2-D, removing noise or redundant features before clustering, speeding up downstream models.

#### Anomaly detection: isolation forest

An isolation forest builds random trees that split on random features at random values. Anomalies get isolated in fewer splits, so a short average path length means "unusual". A common unsupervised starting point for fraud.

### Combining supervised and unsupervised

- Clusters as features: a segment ID feeds a supervised model.
- Self-supervised pretraining, then supervised fine-tuning: an embedding model or LLM is pretrained on unlabeled text, then fine-tuned on labels. The LoRA fine-tune of Granite Guardian on age-banded labels follows this pattern.
- Semi-supervised: a few labeled examples plus many unlabeled ones, e.g. a few confirmed fraud cases among millions of transactions.
- Fraud in banking typically uses both: a supervised classifier on confirmed fraud and chargebacks for known patterns, and unsupervised anomaly detection for new patterns with no labels yet. A good point to raise with a financial-services interviewer.

### Where it shows up on my resume

- Granite Guardian threshold tuning: supervised classification, unsafe or not per category, threshold tuned.
- Gap-risk classifier + GraphSAGE: supervised classification, will this control have a gap (AUC).
- Turfco weekly demand: supervised regression, jobs per week per service line (MAPE).
- Turfco quote-to-booking: supervised classification, booked or not (LightGBM).
- Santander k-means: unsupervised clustering, 6 customer profiles without labels.
- Santander LightGBM ranker: supervised ranking, which products are added next month (MAP@7).
- RAG embeddings: self-supervised pretrained models, used as-is for similarity search.

Interview line: "Most of my work is supervised: classification at Platinum and Turfco, regression for demand, and ranking at Santander. On the unsupervised side, I segmented about 950K bank customers with k-means, which meant choosing k, scaling, and handling skewed income, and then interpreting the segments so they were usable."

## Predictive Modeling

Predictive modeling uses historical data to predict an outcome that is unknown at the moment a decision is needed. Example: when a Turfco quote is sent, will the customer book? It is supervised learning aimed at a business decision.

### Workflow, start to end

1. Define the target and prediction moment: what you predict and when. Example: booked within 30 days, predicted when the quote is sent.
2. Collect features known at that moment: price, service, lot size, pricing rule. A feature that only exists after the outcome is leakage. Example: "deposit received" perfectly predicts booking but isn't known when the quote goes out.
3. Split: train, validation and test sets, by time if the data is time-ordered.
4. Baseline: a simple reference to beat. Examples: the base booking rate (31%), a logistic regression, or "same week last year" for demand. The Santander popularity benchmark is one.
5. Model: usually gradient-boosted trees for tabular data, or a regression with explicit structure for small time series.
6. Evaluate: on the test set, with a metric tied to the decision (AUC, log loss, MAPE).
7. Decide: turn predictions into an action. Example: choose price multipliers that maximize expected revenue (see [Optimization](#optimization)).
8. Monitor: watch for drift after deployment (see [Deployment and Scalability](#deployment-and-scalability)).

### Decision trees

#### Structure

A decision tree is a set of nested if/else rules learned from data.

- Internal node: tests one feature against a threshold. Example: price < $150?
- Branch: the yes or no path out of a node.
- Leaf: holds the prediction. For classification, the fraction of positives in that leaf (0.8 means 80% of training quotes that landed there were booked). For regression, the mean target of the training rows there (142 jobs).

#### Prediction, start to end

1. Enter: a new row starts at the root.
2. Route: at each node, its feature value is compared with the threshold and it goes left or right.
3. Land: it reaches a leaf.
4. Output: the leaf's value is the prediction.

#### Training, start to end (CART)

1. Start: all training rows sit at the root.
2. Search: try every feature and candidate threshold, and measure how much each split would reduce impurity (how mixed the labels in a node are).
3. Pick: choose the split with the largest reduction.
4. Recurse: repeat on each child node.
5. Stop: when a rule triggers, such as maximum depth reached, too few rows in a node, or no split helps enough.

Impurity measures:

- Gini (classification) = 1 − Σ pₖ², where pₖ is the fraction of class k in the node. 0 when pure, 0.5 at a 50/50 binary mix.
- Entropy (classification) = −Σ pₖ log pₖ. Behaves similarly.
- Variance or MSE (regression): how spread out the target values in the node are.

Worked example, 10 quotes, 5 booked. Root Gini = 1 − (0.5² + 0.5²) = 0.5.

```
Split on price < $150:
  left:  5 quotes, 4 booked → Gini = 1 − (0.8² + 0.2²) = 0.32
  right: 5 quotes, 1 booked → Gini = 0.32
  weighted = 0.32, reduction = 0.5 − 0.32 = 0.18

Split on service = aeration:
  left:  6 quotes, 3 booked → Gini = 0.5
  right: 4 quotes, 2 booked → Gini = 0.5
  reduction = 0
```

The tree picks the price split. The search is greedy: it takes the best split now and never revisits it, so the final tree is good but not guaranteed to be the best possible.

#### Why trees suit tabular data

- Non-linear relationships: booking odds can drop sharply above a price point. A tree puts a threshold there; a linear model can only fit a straight slope.
- Interactions: "large lot AND aeration" is just a split followed by another split, with no hand-built feature.
- No scaling needed: a split only asks whether a value is above or below a threshold, so it depends on order, not magnitude. Standardizing income changes nothing, unlike k-means.
- Robust to feature outliers: a $10M income lands on the far side of a threshold and distorts nothing.
- Missing values: LightGBM learns which branch missing values should take.

#### Where a single tree breaks

- High variance: a small change in the training data can produce a completely different tree.
- Overfitting: grown deep enough, every training row gets its own leaf, giving 100% on training data and poor test results.
- Step-shaped predictions: the output jumps between leaf values instead of changing smoothly.
- No extrapolation: a leaf only outputs values seen in training. If this spring is bigger than any week in the data, the prediction is capped at the largest leaf value.

The fix is to combine many trees, by bagging or boosting.

### Ensembles: bagging and boosting

#### Bagging and random forests (reduce variance)

1. Sample: draw a bootstrap sample of n rows with replacement. About 63% of rows appear, some twice.
2. Grow: grow a deep tree on it. Random forests also restrict each split to a random subset of features, e.g. √d of the d features, so the trees differ.
3. Repeat: hundreds of trees, built independently and in parallel.
4. Combine: average for regression, vote for classification.

Each deep tree has low bias and high variance; averaging many trees that make different errors cancels much of the variance. Rows left out of a tree's sample (out-of-bag rows) give a free validation estimate.

#### Boosting (reduce bias)

Trees are built one after another, and each new tree focuses on what the ensemble so far still gets wrong. The trees are shallow (weak learners); the strength comes from adding many.

- Random forest: independent deep trees, averaged. Hard to overfit by adding trees, less tuning.
- Gradient boosting: sequential shallow trees, summed. Usually more accurate on tabular data, but more hyperparameters, and it overfits if you add too many trees.

### Gradient boosting

#### The loop, start to end

1. Start: one constant prediction for every row. Regression uses the mean of the target; binary classification uses the log-odds of the base rate.
2. Compute errors: for each row, the negative gradient of the loss with respect to the current prediction, i.e. which direction and how far that row's prediction should move. For MSE this is the residual, actual − predicted.
3. Fit a tree: a small tree whose target is those gradients. It finds groups of rows that are wrong in the same direction.
4. Add it: add the tree's output × the learning rate to every row's prediction.
5. Repeat: back to step 2, for n_estimators rounds or until validation loss stops improving (early stopping).

The final prediction is the starting constant plus the scaled outputs of all the trees.

#### Regression example: weekly jobs

Four weeks: spring 140 and 160, fall 60 and 40.

1. Start: F₀ = mean = 100. Residuals: +40, +60, −40, −60.
2. Tree 1: splits on "spring?". Leaf values: spring +50, fall −50.
3. Add with learning rate 0.1: spring becomes 105, fall 95. New residuals: 35, 55, −35, −55.
4. Tree 2: same split, leaves +45 and −45. Spring becomes 109.5, fall 90.5.

Each round closes 10% of the remaining seasonal gap. Once that residual is small, later trees split on other features, such as weather, to separate 140 from 160. Big patterns are learned first, finer ones later.

#### Why it's called gradient boosting

For MSE, the negative gradient is exactly the residual, so "fit a tree to the residuals" and "fit a tree to the negative gradients" are the same thing. Framing it as gradients means the same loop works for any differentiable loss: log loss, ranking losses (the Santander ranker), Huber, and others. Each round is a gradient-descent step in "function space": instead of nudging a weight, you add a tree.

LightGBM and XGBoost also use the second derivative (Hessian) of the loss to set each leaf's value, a Newton step, which gives more accurate steps per tree.

#### Classification example: quote-to-booking odds

Classification works in log-odds space:

- Odds = p / (1 − p). At a 31% booking rate, odds = 0.31 / 0.69 = 0.45.
- Log-odds = ln(0.45) = −0.80. It can be any real number, so trees can add to it freely.
- The sigmoid p = 1 / (1 + e⁻ᶠ) converts log-odds F back to a probability.

1. Start: every quote begins at F₀ = −0.80, i.e. p = 0.31.
2. Gradients: with log loss, each row's negative gradient is y − p. A booked quote gets 1 − 0.31 = +0.69; an unbooked one gets 0 − 0.31 = −0.31.
3. Fit a tree: it finds, for example, that cheap aeration quotes on small lots have mostly positive gradients, so that leaf gets a positive value.
4. Update: a quote in that leaf moves from −0.80 to, say, −0.30, which is p = 1 / (1 + e⁰·³) ≈ 0.43.

This is why the bullet says "odds": the model's raw output is log-odds, and it becomes a booking probability only through the sigmoid.

#### Hyperparameters

The cross-model list is under [Tuning](#tuning). For gradient boosting:

- learning_rate (e.g. 0.05) and n_estimators (e.g. 1,000): a smaller learning rate needs more trees but usually generalizes better. Set n_estimators high and let early stopping on the validation set pick the actual number.
- num_leaves (default 31) and max_depth: how complex each tree can be. More leaves fit more interactions and overfit sooner.
- min_child_samples (default 20): the minimum rows in a leaf, so leaves can't fit a handful of rows.
- subsample / bagging_fraction (e.g. 0.8): each tree sees a random 80% of rows, borrowing bagging's variance reduction.
- colsample_bytree / feature_fraction (e.g. 0.8): each tree sees a random 80% of features.
- lambda_l1 / lambda_l2: L1 and L2 penalties on leaf values, shrinking extreme leaves. Same idea as [L1 and L2 Regularization](<../../../../AI/Machine Learning.md#l1-and-l2-regularization>).

### What makes LightGBM different

Library usage goes in [Technologies.md](Technologies.md). The concepts:

- Histogram-based splits: each feature is bucketed into at most 255 bins, so a split search checks about 255 thresholds instead of every unique value. The main source of its speed on millions of rows.
- Leaf-wise growth: instead of growing level by level (XGBoost's classic mode), it always splits the leaf that reduces loss the most. Loss drops faster per tree, but trees become deep and lopsided, so on small data it overfits unless num_leaves, max_depth and min_child_samples are kept in check.
- Native categoricals and missing values: categorical columns can be passed without one-hot encoding, and NaNs are routed to whichever branch helped most during training.
- Extra speed tricks: it samples rows with small gradients less often (they're already well predicted) and bundles sparse features that are rarely non-zero together.

Alternatives: XGBoost has very similar accuracy and is now also histogram-based. CatBoost is strongest on high-cardinality categoricals and uses symmetric trees. The choice among the three rarely matters as much as feature engineering and avoiding leakage.

### Interpreting a tree model

Banks and their regulators must be able to explain why a model scored someone a certain way, so expect this follow-up from a financial-services client.

- Feature importance (gain): the total loss reduction from all splits on a feature. Better than split count, which only counts how often a feature was used. Both are global, and both favor features with many unique values.
- SHAP values: break one prediction into per-feature contributions that add up exactly. Example in log-odds: base −0.80, price +0.60, lot size −0.10, total −0.30, so p = 0.43. "Price pushed this quote up the most." TreeSHAP computes these exactly and quickly for tree models.
- Monotone constraints: force the output to only rise, or only fall, as a feature increases. Example: booking probability should never rise as price rises. LightGBM supports this per feature. It makes the model more trustworthy for pricing, and regulators like it.

### Calibration

If a decision multiplies a probability by money, as in expected revenue = P(book | price) × price, the probability must be calibrated: a calibrated 0.4 means about 40% of such quotes actually book.

- Boosted trees trained on log loss are often close to calibrated.
- Upweighting the positive class (scale_pos_weight) or heavy regularization distorts probabilities.
- Check: a calibration curve (predicted vs actual rate in bins), or the Brier score (mean squared error of the probabilities).
- Fix: isotonic or Platt (sigmoid) calibration fitted on held-out data.

### Choosing a model family

Use trees, in practice gradient-boosted ones like LightGBM, when:

- The data is tabular. Mixed numeric and categorical columns are where boosted trees usually beat neural nets.
- Relationships are non-linear or interact, e.g. "high income AND young" matters. Trees find this without hand-built features.
- You want little preprocessing. Trees need no feature scaling and handle missing values and outliers well.
- Data is small to medium. Neural nets need far more data to win.
- You need some explainability, via feature importance or SHAP.

Linear model: the relationship is roughly linear, you need clear coefficients, or you need to extrapolate beyond the training range (trees can't). Classic credit scorecards are logistic regression for this reason.

Regression with explicit trend and season terms: a small seasonal time series. The Turfco demand model (statsmodels) is more stable on a couple of years of weekly data than a tree model, and it can extrapolate a trend.

Neural network: the data is unstructured (images, text, audio, graphs) or there's a huge amount of it.

### Common pitfalls

1. Target leakage: a feature that encodes the outcome, e.g. "deposit received", or follow-up calls counted after the booking.
2. Random split on time data: future rows leak into training. Use a time-based split.
3. Class imbalance: with 2% fraud, use AUC or PR-AUC rather than accuracy, and recalibrate if you reweight classes.
4. Tuning on the test set: the test score becomes optimistic. Tune on validation and touch test once.
5. Too many trees without early stopping: validation loss starts rising while training loss keeps falling.

### Where it shows up on my resume

- Turfco quote-to-booking: a LightGBM binary classifier predicting P(book) from price, service, lot size and pricing rules. Its probabilities feed the revenue optimization, so calibration and monotone price behavior are natural follow-ups.
- Turfco weekly demand: a predictive regression, deliberately not trees (small seasonal series, needs extrapolation).
- Platinum gap-risk classifier: a tabular predictive model on evidence age, finding severity and past outcomes (0.84 AUC before GraphSAGE).
- Santander ranker: gradient boosting with a ranking loss instead of log loss (see [Recommender Systems](#recommender-systems)).

Interview line: "For tabular problems I start with a simple baseline, then use gradient-boosted trees, usually LightGBM. They handle non-linear effects and interactions, need no scaling, and deal with missing values. I tune with early stopping on a time-based validation split and explain predictions with SHAP. When the data is a small seasonal series, I use a regression with explicit seasonal terms instead, because trees can't extrapolate."

### Likely questions

- How does gradient boosting work? Start from a constant, fit each new shallow tree to the gradients of the loss, add it scaled by the learning rate, and stop when validation loss stops improving.
- Bagging vs boosting? Bagging averages independent deep trees to cut variance. Boosting adds sequential shallow trees to cut bias.
- How do you prevent overfitting in LightGBM? A lower learning rate with early stopping, limits on num_leaves and max_depth, min_child_samples, row and feature subsampling, and L1/L2 on leaves.
- Why not a neural net on tabular data? On small-to-medium tabular data, boosted trees usually win with far less tuning and data. Neural nets win on unstructured data.
- Do trees need scaling? No, because splits depend only on the order of values.

## Recommender Systems

## Deep Learning

## Graph-Based Learning

## NLP, GenAI and LLMs

## Optimization

### Gradient descent and the learning rate

The gradient ∇L is the slope of the loss with respect to a parameter: which way the loss increases and how steeply. Gradient descent steps the parameter the opposite way.

Update rule: $w' = w - \eta \nabla L$, where $\eta$ is the learning rate (step size).

Example: $L(w) = w^2$, so $\nabla L = 2w$. At $w = 3$ the gradient is 6.

- With $\eta = 0.1$: $w = 3 - 0.6 = 2.4$. Each step moves steadily toward the minimum at 0.
- With $\eta = 1$: $w = 3 - 6 = -3$. You overshoot, and keep bouncing between 3 and −3 forever.
- With $\eta > 1$: each step overshoots further and the loss diverges.

Optimizers: Batch GD, SGD and mini-batch, Adam and AdamW.

## Model Evaluation

## Tuning

### Hyperparameter examples

A hyperparameter is a setting chosen before training rather than learned from data, e.g. the learning rate. Parameters, such as weights or tree split thresholds, are learned.

- Training in general: learning rate, batch size, number of epochs, optimizer (e.g. AdamW).
- LoRA: the rank r, alpha (how strongly the adapter's output is scaled), which layers get adapters.
- LightGBM: num_leaves, max_depth, n_estimators (number of trees), learning_rate, min_child_samples.
- k-means: k, the number of clusters (6 in the Santander segmentation).
- HNSW: M, ef_construction, ef.
- RAG: chunk size, chunk overlap, top-k.
- LLM generation: temperature, top-p, max tokens.

## Deployment and Scalability
