# Lesson Plan: Adaptive Monte Carlo Localization

**Duration:** 30 minutes  
**Tool:** AMCL Visualizer  
**Prerequisites:** Students have completed the particle filter belief propagation activities and are familiar with basic MCL, N_eff, and the measurement likelihood weight.

---

## Segment 1 — The Cost of a Fixed Particle Count (5 min)

**Setup.** Open the visualizer with both KLD and Augmented set to **OFF**. This is the baseline fixed-count particle filter the students already know.

**Demonstration.**
Start from a *Known* prior and drive a straight path for 15–20 steps. Point out that the particle count N is flat in the chart — the filter uses the same number of particles whether the belief is a tight ellipse or a diffuse cloud. Ask students: when the robot is well-localized, what are most of those particles doing? The answer — sampling regions of near-zero probability — motivates the rest of the lesson.

**Key question to pose:**
> "If we could measure how complex the current belief is, could we use that to decide how many particles we actually need?"

---

## Segment 2 — KLD-Sampling: Matching Resources to Complexity (10 min)

**Setup.** Turn KLD **ON**, leave Augmented **OFF**.

**Concept (2 min).** The core idea is straightforward: tile the state space into bins. The number of occupied bins is a proxy for how many distinct hypotheses the filter is tracking. The KLD bound (Eq. 8.10) answers the question: given k occupied bins, how many particles do I need to guarantee that my sample distribution is within ε of the true distribution with high probability? Write the formula on the board:

$$N \geq \frac{k-1}{2\varepsilon}\left(1 - \frac{2}{9(k-1)} + z_{1-\delta}\sqrt{\frac{2}{9(k-1)}}\right)^3$$

Students do not need to derive this — the key points are (1) N grows with k, meaning a more complex belief requires more particles, and (2) ε is a tunable tolerance on the approximation error.

**Demonstration (5 min).**

1. Reset with *Known* prior. Drive forward slowly and watch N in the chart. It should be low — the belief is unimodal and most bins are empty.
2. Reset with *Global (uniform)* prior. N should immediately jump near N_max. Drive a few steps and watch N fall as the belief concentrates.
3. Set ε to 0.25 (large). N_max drops noticeably. Ask: what are we trading off by tolerating a larger KL error?
4. Enable *KLD bin occupancy* in the display. Students can now see directly which state-space cells are occupied and watch the bin count k update in the stats bar.

**Key point to land:**
> "KLD-sampling is not a heuristic — it is a principled bound. You are explicitly choosing how wrong you are willing to be about the belief, and the sample size follows from that choice."

---

## Segment 3 — The Failure Mode: Kidnapping (5 min)

**Setup.** Turn KLD **ON**, Augmented still **OFF**. Start from a *Known* prior, drive until the filter is well-converged (tight ellipse, N near N_min).

**Demonstration.**
Press **K** (or the Kidnap button). The true robot teleports; the particles remain clustered at the old location. Watch what happens:

- The measurement weights immediately collapse — the particle set is a terrible explanation of the new measurements.
- w_fast/w_slow drops sharply in the chart.
- Because Augmented is off, the filter cannot recover. N stays low (the belief looks confident from the bin count perspective), and the particle cloud stays frozen at the wrong location.

Let it run for 10–15 steps. The filter will never recover.

**Key question to pose:**
> "Why does KLD-sampling make this *worse* than a fixed-count filter? What information is it using to set N, and why is that information wrong after a kidnap?"

The answer: KLD sees few occupied bins (the cloud is tight) and keeps N low, precisely when the filter needs more particles to search broadly. The bin count measures spread in the current belief, not reliability of that belief.

---

## Segment 4 — Augmented MCL: Detecting and Recovering from Failure (8 min)

**Setup.** Turn Augmented **ON**. Keep KLD on.

**Concept (3 min).** The augmented filter tracks two exponential averages of the mean particle weight:

$$\bar{w}_{slow} \leftarrow \bar{w}_{slow} + \alpha_{slow}(\bar{w} - \bar{w}_{slow})$$
$$\bar{w}_{fast} \leftarrow \bar{w}_{fast} + \alpha_{fast}(\bar{w} - \bar{w}_{fast})$$

w_slow tracks the long-run average quality of the filter's explanations. w_fast tracks the recent average. When w_fast drops below w_slow, the filter is doing worse than its historical average — a signal that the particle set may have lost the robot. The injection probability:

$$P_{inject} = \max\left(0,\ 1 - \frac{\bar{w}_{fast}}{\bar{w}_{slow}}\right)$$

controls how aggressively the filter responds. Emphasize the rate asymmetry: α_fast must be significantly larger than α_slow, otherwise the filter cannot detect a sudden failure. Ask students why setting α_fast = α_slow would make detection impossible.

**Demonstration (5 min).**

1. From a converged state, press **K**. Point out the orange line in the chart dropping and the orange particles appearing immediately — injected uniformly at random.
2. Within 5–10 steps the filter should recover, with the particle cloud recentering on the true location.
3. Now increase α_slow to 0.05 (close to α_fast). Kidnap again. Recovery is slower or fails — the slow average chases the fast one, eliminating the contrast.
4. Restore α_slow to 0.001. Increase σ_range to 1.5 m (weak sensor). Kidnap. Recovery should still occur but takes more steps — the injection particles are initialized at random, and weak measurements cannot quickly up-weight the correct ones.

**Key point to land:**
> "The w_fast/w_slow ratio is a detector for localization failure. It does not know *why* the filter failed — it only knows that the current particles are a poor match to the measurements. That is enough to trigger recovery."

---

## Segment 5 — The Four Configurations: Putting It Together (2 min)

Without resetting, have students toggle KLD and Augmented through all four combinations while watching the chart.

| KLD | Augmented | Character |
|-----|-----------|-----------|
| OFF | OFF | Fixed N, no recovery — baseline PF |
| ON  | OFF | Efficient, but kidnap is fatal |
| OFF | ON  | Recoverable, but wastes particles when confident |
| ON  | ON  | Full AMCL: efficient under normal operation, recoverable under failure |

The lesson closes by returning to the opening question: the cost of a fixed particle count is waste during confident phases. KLD eliminates that waste. Augmented MCL adds the failure detector. Together they define the algorithm as deployed in ROS.

---

## Timing Summary

| Segment | Topic | Time |
|---------|-------|------|
| 1 | Fixed-count baseline, motivation | 5 min |
| 2 | KLD-sampling concept + demo | 10 min |
| 3 | Kidnap failure mode | 5 min |
| 4 | Augmented MCL concept + demo | 8 min |
| 5 | Four-configuration synthesis | 2 min |

---

**Notes for delivery.** Segments 3 and 4 work best if you do not tell students in advance what will happen when you press Kidnap — let them see the failure first, then motivate the fix. The contrast between the irrecoverable case (Segment 3) and the recovery case (Segment 4) is the central pedagogical moment of the lesson and should not be rushed.
