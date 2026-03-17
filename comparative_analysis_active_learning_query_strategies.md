# Comparative Analysis of Active Learning Query Strategies

## 1) Why query strategy matters
In pool-based active learning, a model selects which unlabeled examples should be annotated next. The query strategy is the decision rule that ranks candidate examples by expected value. A good strategy can cut annotation cost significantly while maintaining target model quality.

---

## 2) Common query strategies

### A. Uncertainty Sampling
**Idea:** Query examples where the model is least certain.

**Typical variants**
- **Least confidence:** pick smallest max class probability.
- **Margin sampling:** pick smallest gap between top-2 class probabilities.
- **Entropy sampling:** pick highest predictive entropy.

**Pros**
- Simple, fast, and strong baseline.
- Works well when confidence estimates are reasonably calibrated.

**Cons**
- Can over-focus on outliers/noisy samples.
- Tends to sample many similar points (low diversity).

---

### B. Query-by-Committee (QBC)
**Idea:** Train multiple models (committee) and query where they disagree most.

**Disagreement measures**
- Vote entropy
- KL divergence among predictive distributions
- Pairwise disagreement

**Pros**
- Captures epistemic uncertainty better than single-model uncertainty.
- More robust when one model is miscalibrated.

**Cons**
- Higher compute/memory cost.
- Requires constructing and maintaining model diversity.

---

### C. Expected Model Change / Expected Gradient Length
**Idea:** Query examples expected to cause largest parameter update if labeled.

**Pros**
- Directly ties selection to learning dynamics.
- Often effective in deep models with representation learning.

**Cons**
- Computationally expensive (needs gradient-based approximations).
- Can be unstable early in training.

---

### D. Expected Error Reduction (EER)
**Idea:** Query labels that are expected to minimize future generalization error the most.

**Pros**
- Decision-theoretically appealing objective.

**Cons**
- Usually intractable; requires approximations and extra evaluation loops.
- Expensive for large pools and modern deep architectures.

---

### E. Density-Weighted / Representativeness-Aware Sampling
**Idea:** Prefer uncertain examples that are also representative of the data distribution.

**Pros**
- Reduces outlier bias of pure uncertainty sampling.
- Better coverage of high-density regions.

**Cons**
- Requires similarity/density estimation (can be costly).
- Sensitive to embedding quality and distance metric.

---

### F. Diversity-Based Batch Selection
**Idea:** For batch querying, choose a set that is collectively diverse (e.g., core-set, k-center, submodular selection).

**Pros**
- Avoids redundant labels in the same batch.
- Works well with embedding-based models.

**Cons**
- Extra optimization overhead.
- May underweight uncertainty if used alone.

---

### G. Bayesian / BALD-style Methods
**Idea:** Use Bayesian uncertainty to maximize information gain about model parameters.

**Pros**
- Strong at handling epistemic uncertainty.
- Often better calibrated than deterministic confidence methods.

**Cons**
- Requires MC dropout/ensembles or Bayesian approximations.
- Higher inference-time cost.

---

### H. Learning-Based (Meta or Reinforcement) Query Policies
**Idea:** Learn the query policy from prior tasks or through optimization.

**Pros**
- Can outperform hand-crafted heuristics in matched domains.
- Flexible objective design.

**Cons**
- Needs additional training data/tasks and careful transfer.
- Harder to interpret and operationalize.

---

## 3) Side-by-side comparison

| Strategy | Label Efficiency | Compute Cost | Robustness to Noise/Outliers | Batch Suitability | Typical Use Case |
|---|---|---|---|---|---|
| Uncertainty Sampling | Medium–High | Low | Low–Medium | Medium | Strong baseline, quick iteration |
| Query-by-Committee | High | Medium–High | Medium–High | Medium | When uncertainty quality is critical |
| Expected Model Change | Medium–High | High | Medium | Medium | Deep models where gradients are accessible |
| Expected Error Reduction | High (theoretical) | Very High | Medium | Low–Medium | Small/medium problems with heavy compute budget |
| Density-Weighted | High | Medium | High | Medium | Imbalanced or noisy pools |
| Diversity/Core-set | Medium–High | Medium | Medium–High | High | Large-batch annotation workflows |
| BALD/Bayesian | High | High | High | Medium | Safety-critical or low-data regimes |
| Learning-Based Policies | Potentially Very High | Very High (setup) | Variable | High | Repeated similar tasks, AutoML pipelines |

---

## 4) Practical recommendations

1. **Start simple:** entropy or margin uncertainty is usually the best first baseline.
2. **For batch AL:** combine uncertainty + diversity (e.g., top uncertain then core-set prune).
3. **For noisy data:** add representativeness constraints or density weighting.
4. **For high-stakes tasks:** prefer committee/Bayesian variants for epistemic uncertainty.
5. **Track calibration:** reliability metrics (ECE, Brier score) help diagnose bad uncertainty.
6. **Evaluate by labeling budget:** compare AUC of performance-vs-labeled-samples, not just endpoint accuracy.

---

## 5) Suggested experimental protocol for fair comparison

- Use identical model architecture, seed set, and budget schedule across strategies.
- Run multiple seeds (>= 3) because AL variance is often high.
- Report:
  - Performance at each budget step.
  - Area under learning curve.
  - Annotation-time and compute-time overhead.
- Separate **oracle label cost** from **selection compute cost**.
- Include ablations for batch size and calibration method.

---

## 6) Bottom line
No single query strategy is universally best. In practice, most teams get the best cost-performance trade-off from **hybrid methods** that combine:
- uncertainty (informativeness),
- diversity (non-redundancy), and
- representativeness (distribution coverage).

If implementation simplicity is a constraint, start with **entropy sampling + diverse batch selection** and iterate from there.
