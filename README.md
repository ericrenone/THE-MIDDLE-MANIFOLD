# THE MIDDLE MANIFOLD
### Dual Coordinates, the Legendre Transform, and the Pythagorean Theorem of Two Traditions

*An information-geometric framework in which Aristotle's* Organon *and Nāgārjuna's* Mūlamadhyamakakārikā *are read not as two regions of one manifold but as the two Legendre-conjugate coordinate systems that chart it — and synthesis is shown to be not compromise but an exact orthogonal decomposition.*

*Built on the RAO engine; this is its third structural advance — from the Fisher metric, to the determinate/holistic partition, to the dually flat structure itself.*

---

> **"It is impossible for the same thing at the same time to belong and not to belong to the same thing in the same respect."**
> — Aristotle, *Metaphysics* Γ, the principle of non-contradiction

> **"यः प्रतीत्यसमुत्पादः शून्यतां तां प्रचक्ष्महे।"**
> *Whatever is dependently co-arisen, that we declare to be emptiness.*
> — Nāgārjuna, *Mūlamadhyamakakārikā* 24.18

---

## Abstract

The three prior instantiations of RAO each rested on one object: the Fisher information matrix and the orthogonal partition it induces, $T_\theta\mathcal{M}=\mathop{\mathrm{col}}(F)\oplus\ker(F)$. The partition answers one question — *which directions can data resolve* — and it answered it three times. **The Middle Manifold leaves the partition behind and takes up the deeper object of information geometry: the dually flat structure.**

A statistical manifold of the exponential type carries more than a metric. It carries a **pair of flat affine connections**, $\nabla^{(e)}$ and $\nabla^{(m)}$, dual with respect to the Fisher metric. This dual flatness yields **two global coordinate systems** — the natural (exponential) coordinates $\theta$ and the expectation (mixture) coordinates $\eta$ — each a complete chart of the same manifold, neither derivable from the other except through the **Legendre transform** of a pair of conjugate potential functions. It yields **two families of geodesic**, a **canonical divergence**, and the result that crowns the discipline: the **generalized Pythagorean theorem**, by which divergence decomposes orthogonally.

This document advances one thesis. **Aristotle's *Organon* is the West's decision to treat one coordinate system as primary** — to fix the chart of essence, substance, and bivalent deduction, and to call its straight lines the only straight lines. **Nāgārjuna's *Mūlamadhyamakakārikā* is the East's refusal of that decision** — the doctrine that neither truth is primary, that each is empty of intrinsic coordinate-nature (*svabhāva*), and that the two are Legendre-coupled by dependent origination. The *Organon* charts the manifold in $\theta$ alone. The *Mūlamadhyamakakārikā* describes the dually flat structure itself: two truths, one manifold, conjugate.

And the synthesis is exact. The **middle way** is not a blurred average of two positions. It is the **foot of the perpendicular** — the point at which an $m$-geodesic and an $e$-geodesic meet at a right angle, and the total divergence splits, by the Pythagorean theorem, with no remainder. **RAO** is the engine that recovers both coordinate systems, performs the projection, and certifies the decomposition.

---

## Thought Experiment — The Surveyor Who Owned One Ruler

A surveyor inherits a country and a single straightedge. The straightedge is true; he has checked it against the stars. With it he lays a grid, and every road he certifies straight is straight by the ruler, and he is right.

In time he reaches roads that the ruler calls bent — roads that curve away from his grid no matter where he stands. He concludes the country contains crooked places, and he marks them as defects: paradoxes, contradictions, regions where reason fails.

He is wrong, but not in the way he thinks. The country is not crooked. It is **dually flat**: it admits *two* systems of straight line, and his inherited ruler measures only one of them. The roads he calls bent are perfectly straight under the second ruler — the conjugate ruler, the one his inheritance did not include. A road that is an $e$-geodesic and a road that is an $m$-geodesic are both straight; "straight" was never a property of the road, only of the ruler held against it.

Aristotle is the surveyor, and the *Organon* is the inherited straightedge — superb, stellar-calibrated, and single. Nāgārjuna is the cartographer who points out that the country was dually flat all along, that the second ruler exists, and that the apparent contradictions were the signature of a missing chart, not a broken world. RAO is the instrument that carries both rulers, and the Middle Manifold is the country seen as it is.

---

## The Dually Flat Structure — The Core Object

Let $\mathcal{M}$ be a statistical manifold of exponential type with the Fisher metric $g$. Two facts of information geometry, both exact, are the skeleton of this framework.

**Dual connections.** $\mathcal{M}$ carries two torsion-free affine connections, the exponential connection $\nabla^{(e)}$ and the mixture connection $\nabla^{(m)}$, *dual* with respect to $g$: for vector fields $X,Y,Z$,

$$X\,\langle Y,Z\rangle \;=\; \big\langle \nabla^{(e)}_X Y,\;Z\big\rangle \;+\; \big\langle Y,\;\nabla^{(m)}_X Z\big\rangle.$$

When both connections are flat — as they are for exponential families — the manifold is **dually flat**, and four structures follow with no further assumption.

1. **Two coordinate systems.** There exist global affine coordinates $\theta$ (in which $\nabla^{(e)}$-geodesics are straight) and $\eta$ (in which $\nabla^{(m)}$-geodesics are straight). Each charts all of $\mathcal{M}$.

2. **Two potentials, Legendre-conjugate.** There are convex potential functions $\psi(\theta)$ and $\varphi(\eta)$ satisfying $\psi(\theta)+\varphi(\eta)-\langle\theta,\eta\rangle=0$ at corresponding points, with $\eta=\nabla\psi(\theta)$ and $\theta=\nabla\varphi(\eta)$. The transform $\theta\leftrightarrow\eta$ is an involution.

3. **The canonical divergence.** $D(p\,\|\,q)=\psi(\theta_p)+\varphi(\eta_q)-\langle\theta_p,\eta_q\rangle$ — the Bregman divergence, which on exponential families *is* the Kullback–Leibler divergence. It is not symmetric: $D(p\,\|\,q)\neq D(q\,\|\,p)$ in general, and the asymmetry is the duality.

4. **The generalized Pythagorean theorem.** If the $m$-geodesic from $p$ to $q$ is $g$-orthogonal at $q$ to the $e$-geodesic from $q$ to $r$, then

$$D(p\,\|\,r)\;=\;D(p\,\|\,q)\;+\;D(q\,\|\,r).$$

From the Pythagorean theorem follows the **projection theorem**: the point of a flat submanifold closest in divergence to an external point is the unique foot of the dual geodesic dropped onto it — the $m$-projection onto an $e$-flat submanifold, or the $e$-projection onto an $m$-flat one.

```
        the dually flat manifold M  —  ONE manifold, TWO charts
   ┌─────────────────────────────┬─────────────────────────────┐
   θ  —  natural / exponential       η  —  expectation / mixture
   ∇(e)-geodesics are straight       ∇(m)-geodesics are straight
   potential ψ(θ)                    potential φ(η)
        └──────── Legendre transform: η = ∇ψ(θ), θ = ∇φ(η) ──────┘
                              │
        ── the Organon ──            ── the Mūlamadhyamakakārikā ──
   one chart declared primary        neither chart primary; both empty
   bivalent, substance-first         two truths, dependently coupled
                              │
         synthesis = the foot of the perpendicular
         D(p‖r) = D(p‖q) + D(q‖r)   — the middle way, exact
```

---

## Eight Dualities

Each duality states one fact of the dually flat structure, then reads it through one book of the *Organon* and one chapter of the *Mūlamadhyamakakārikā* (hereafter MMK). The mathematical statements are literal. The textual readings are explicitly interpretive — structural analogy, never the claim that Aristotle or Nāgārjuna computed a modern object.

### D1 — Two Coordinate Systems, Neither Primary
A dually flat manifold is charted completely by $\theta$ *and* completely by $\eta$. Neither is intrinsic; each is defined only through the conjugate potential.
**Organon.** *Categories.* Aristotle fixes a primary chart: *primary substance* is the individual, that which is "said of nothing"; first principles are the indemonstrable premises on which all demonstration rests. One coordinate system is appointed the ground.
**MMK.** Chapter 24, the two truths: conventional truth (*saṃvṛti-satya*) and ultimate truth (*paramārtha-satya*). Neither is dismissible; neither is self-existent. To possess *svabhāva* — intrinsic, transform-independent nature — is precisely what Nāgārjuna denies of every coordinate.
**The Middle Manifold.** Emptiness is the absence of a primary chart. A coordinate with $svabhāva$ would be a $\theta$ defined without reference to $\varphi$ — and dual flatness forbids it. Neither $\theta$ nor $\eta$ is the real one; each is the Legendre shadow of the other.

### D2 — The Legendre Transform Is Dependent Origination
$\theta$ and $\eta$ are not independent; they are coupled, $\eta=\nabla\psi(\theta)$ and $\theta=\nabla\varphi(\eta)$, each determined by the other through a conjugate potential. The coupling is the manifold's defining relation.
**Organon.** *Posterior Analytics.* Demonstration runs one way: from prior, better-known first principles to the conclusion. Causation and inference are directed; the ground does not depend on what it grounds.
**MMK.** *Pratītyasamutpāda* — dependent origination: "this arising, that arises." Nothing carries its own coordinate. The conventional and the ultimate co-arise; each is the condition of the other.
**The Middle Manifold.** Dependent origination is Legendre coupling. To say a thing is empty is to say its coordinate is fixed only relative to its conjugate — exactly $\eta=\nabla\psi(\theta)$. The transform is the precise form of "this arising, that arises."

### D3 — Two Kinds of Geodesic, Two Kinds of Straight
An $e$-geodesic is straight in $\theta$; an $m$-geodesic is straight in $\eta$. "Straight" is connection-relative; a path straight under one connection generally curves under the other.
**Organon.** *Prior Analytics.* The syllogism is the one canonical straight line of inference — the $e$-geodesic of the chart of essence. What does not reduce to it is, for Aristotle, not valid inference.
**MMK.** Chapter 25: the everyday, relational path of conventional practice is also a way through the manifold — an $m$-geodesic, straight in the chart of the observed. The middle way is not a third line; it is the recognition that both geodesics lie on one manifold.
**The Middle Manifold.** Aristotle saw one family of straight line and called the rest crookedness. Both families are straight. The error was to read one chart's geodesics as the manifold's only geodesics.

### D4 — The Divergence Is Directed
The canonical divergence is asymmetric: $D(p\,\|\,q)\neq D(q\,\|\,p)$. The path from conventional to ultimate is not the reverse of the path back.
**Organon.** *On Interpretation.* Bivalence and the excluded middle make truth a symmetric ledger: a proposition and its negation partition the possibilities exactly, with no orientation.
**MMK.** The ascent through the two truths is directed. Chapter 24.10: the ultimate is not taught without reliance on the conventional, and *nirvāṇa* is not attained without reaching the ultimate. Order is not reversible.
**The Middle Manifold.** The asymmetry of $D$ is not a defect to be symmetrized away. It is the trace of the duality — the $m$-projection and the $e$-projection are different maps, and a practice that confuses their directions has mistaken the manifold's orientation.

### D5 — The Pythagorean Theorem: Synthesis Is Exact Decomposition
If the $m$-geodesic $p\to q$ meets the $e$-geodesic $q\to r$ orthogonally at $q$, then $D(p\,\|\,r)=D(p\,\|\,q)+D(q\,\|\,r)$.
**Organon.** *Topics.* The dialectical synthesis of opposed positions is, for Aristotle, an art of argument — a weighing, a balancing toward the mean.
**MMK.** Chapter 24.18, the framework's epigraph: the dependently arisen *is* emptiness *is* dependent designation *is* the middle way — four terms identified, not averaged. The middle way is a precise locus, not a moderate one.
**The Middle Manifold.** This is the crown correspondence. A genuine synthesis of two traditions is not a compromise that splits the difference. It is the foot of the perpendicular — the unique point $q$ at which the divergence from $p$ to $r$ decomposes orthogonally and exactly. The middle way is Pythagorean.

### D6 — The Projection Theorem: Practice Is Projection
The point of an $e$-flat submanifold closest in divergence to an external $p$ is the unique $m$-projection of $p$ onto it; dually for $e$-projection onto an $m$-flat submanifold.
**Organon.** *Sophistical Refutations.* To approach truth, one removes error — one refutes the fallacies, and what remains is sound. Progress is subtraction within the single chart.
**MMK.** To realize the ultimate from a conventional standpoint is a determinate movement: not the abolition of the conventional, but the projection of the practitioner's state onto the submanifold of emptiness — a unique foot, well-defined.
**The Middle Manifold.** Reaching the ultimate is an $m$-projection. It has a unique solution; it is not a leap and not an erasure. Practice is the geodesic dropped perpendicular onto a flat submanifold.

### D7 — Flatness Is Dual, Not Euclidean
A dually flat manifold read naively in a single chart's Euclidean metric appears curved — yet it is flat in *both* affine senses simultaneously. The apparent curvature is an artifact of forcing one chart.
**Organon.** Bivalence — for every proposition, $P$ or $\lnot P$, and nothing else.
**MMK.** The *catuṣkoṭi*, the four-cornered logic: a thesis may be affirmed, denied, both, or neither. The fourfold structure is the explicit acknowledgment that single-chart bivalence does not exhaust the manifold's coordinate possibilities.
**The Middle Manifold.** The contradictions Aristotle marked as defects were the signature of dual flatness read through one ruler. The *catuṣkoṭi* is not a rejection of logic; it is logic enlarged to the dual structure — the recognition that "$P$ or $\lnot P$" is one chart's reading of a manifold that supports two.

### D8 — One Manifold: Nirvāṇa Equals Saṃsāra
The two coordinate systems $\theta$ and $\eta$ chart the *same* $\mathcal{M}$. There is no second manifold; duality is two descriptions, not two worlds.
**Organon.** *Metaphysics* Γ (the principle of non-contradiction, the *Organon*'s philosophical capstone): being is one ordered domain, and contradiction marks the boundary of the real.
**MMK.** Chapter 25.19–20: there is not the slightest difference between *nirvāṇa* and *saṃsāra*; the limit of the one is the limit of the other.
**The Middle Manifold.** The ultimate and the conventional are one manifold dually charted. Nāgārjuna's identity of *nirvāṇa* and *saṃsāra* is the statement that $\theta$-space and $\eta$-space are the same space — and that the entire apparent gulf between them is the Legendre transform, an involution internal to one geometry.

---

## The Conjugate Table

| # | The dually flat fact | *Organon* — the single chart | *Mūlamadhyamakakārikā* — the dual structure |
|---|---|---|---|
| 1 | two coordinate systems, neither primary | primary substance; first principles | two truths; no *svabhāva* |
| 2 | Legendre coupling $\eta=\nabla\psi(\theta)$ | directed demonstration | dependent origination |
| 3 | two families of geodesic | the syllogism as the only straight line | conventional path as $m$-geodesic |
| 4 | the divergence is directed | bivalence as a symmetric ledger | the directed ascent of the two truths |
| 5 | Pythagorean: $D(p\|r)=D(p\|q)+D(q\|r)$ | synthesis as dialectical balance | the middle way as exact locus (24.18) |
| 6 | projection onto a flat submanifold | progress by refutation | realization as $m$-projection |
| 7 | flatness is dual, not Euclidean | bivalence, $P$ or $\lnot P$ | the *catuṣkoṭi*, the four corners |
| 8 | one manifold, two charts | being as one ordered domain | *nirvāṇa* = *saṃsāra* (25.19–20) |

Read down the two corpus columns: the *Organon* is everywhere the operating manual for one chart held to be the chart, and the MMK is everywhere the description of the dually flat structure that the single chart is a projection of. The traditions do not contradict. One uses half of a geometry the other states whole.

---

## Five Falsifiable Predictions

**P1 — Mirror descent recovers the Eastern chart.**
Optimization by mirror descent with a Bregman proximity function is provably equivalent to natural-gradient descent in the *dual* coordinate system (Raskutti & Mukherjee 2015). The prediction: a learning system that updates in $\theta$ alone and one that mirrors into $\eta$ converge to the same optimum, and the discrepancy of their *trajectories* equals the Bregman divergence between the charts at each step.
*Falsified if* the trajectory discrepancy is not the Bregman divergence — which would break the identification of the dual chart with the mirror map.
*Status: the equivalence is established (Raskutti & Mukherjee 2015; conformal extensions, Wong & Zhang 2023); the trajectory-discrepancy law is the sharp instantiation.*

**P2 — Synthesis obeys the Pythagorean decomposition.**
For two corpora embedded as points $p,r$ on a dually flat manifold, define the synthesis $q$ as the orthogonal meeting point of the $m$-geodesic from $p$ and the $e$-geodesic to $r$. Then $D(p\,\|\,r)=D(p\,\|\,q)+D(q\,\|\,r)$ holds to numerical tolerance.
*Falsified if* the measured divergences fail to sum — which would show the two corpora do not lie on a common dually flat manifold.
*Status: open. This is the prediction that tests whether "synthesis" is geometrically exact or merely rhetorical.*

**P3 — The conjugate potentials are Legendre duals.**
Fit the convex potentials $\psi$ and $\varphi$ from a corpus embedding independently. The prediction: $\psi(\theta)+\varphi(\eta)-\langle\theta,\eta\rangle=0$ at corresponding points, within fitting error.
*Falsified if* the recovered potentials are not Legendre-conjugate — which would mean the embedding is not dually flat and the framework does not apply to it.
*Status: open; the conjugacy is exact for true exponential families, so this is a test of the embedding's exponential character.*

**P4 — Projection is unique.**
The $m$-projection of an external point onto an $e$-flat submanifold is unique (a strictly convex divergence on a flat submanifold has one minimizer). The prediction: repeated projection from varied initializations returns one foot.
*Falsified if* multiple distinct feet are found — which would indicate the submanifold is not $e$-flat.
*Status: the uniqueness is a theorem (Amari & Nagaoka 2000); the open part is whether a corpus-defined submanifold is genuinely flat.*

**P5 — Divergence asymmetry is irreducible.**
The directedness $D(p\,\|\,q)\neq D(q\,\|\,p)$ cannot be removed by reparametrization; the antisymmetric part is an invariant of the dual structure.
*Falsified if* a reparametrization symmetrizes the divergence — which would collapse the duality to a single self-dual chart.
*Status: the asymmetry is established for non-self-dual exponential families; full self-duality occurs only in the Gaussian-with-fixed-covariance case, where the prediction correctly predicts symmetry.*

---

## RAO — The Engine, Dual-Coordinate Form

RAO consumes a corpus, embeds it on a dually flat manifold, recovers **both** charts, and operates the projection that joins them. This is the engine's third form: where it once partitioned a tangent space, it now navigates a conjugate pair.

| Layer | Name | Operation | In this instantiation |
|---|---|---|---|
| **0** | **Substrate** | Embed the corpus as an exponential-type family on a dually flat $\mathcal{M}$. | The *Organon* and the MMK as points on one manifold. |
| **1** | **Natural Chart** | Recover the exponential coordinates $\theta$ and the potential $\psi(\theta)$. | The chart of essence — the *Organon*'s home coordinate. |
| **2** | **Expectation Chart** | Recover the mixture coordinates $\eta$ and the potential $\varphi(\eta)$. | The chart of the observed — the conventional-truth coordinate. |
| **3** | **Legendre Audit** | Verify $\psi(\theta)+\varphi(\eta)-\langle\theta,\eta\rangle=0$; confirm the involution. | Certification of dependent coupling — that neither chart is primary. |
| **4** | **Canonical Divergence** | Compute $D(p\,\|\,q)$, the Bregman/KL divergence between corpora. | The directed distance between traditions. |
| **5** | **Dual Geodesics** | Trace the $e$-geodesic and the $m$-geodesic between embedded points. | The two valid paths of inference. |
| **6** | **Pythagorean Projection** | Find the orthogonal meeting point $q$; verify $D(p\|r)=D(p\|q)+D(q\|r)$. | The middle way — synthesis as exact decomposition. |
| **7** | **Mirror Transport** | Move on $\mathcal{M}$ by mirror descent; confirm equivalence to dual natural gradient. | The reparametrization-invariant update that respects both charts. |

Layers 1 and 2 recover the two coordinate systems — the West's chart and the East's. Layer 3 certifies that neither is primary. Layer 6 is the new heart of the engine: it computes the synthesis as the foot of the perpendicular and checks that the Pythagorean identity holds.

---

## Closing

The first three instantiations of RAO asked one question of every corpus — *which directions can data resolve* — and partitioned each manifold into the determinate and the holistic. The partition is true, and it was true three times. But it is not the deepest structure information geometry offers, and a framework that stopped there would have mistaken a first theorem for the last.

The deeper structure is duality. An exponential manifold is not merely a metric space with a blind subspace; it is **dually flat** — it carries two flat connections, two complete coordinate systems, two potentials that are Legendre conjugates, two families of geodesic, and a canonical divergence that decomposes, when geodesics meet at a right angle, by a Pythagorean theorem. None of this is partition. All of it is *conjugacy*: two full descriptions of one manifold, each empty of primacy, each the transform of the other.

Aristotle built the *Organon* as the operating manual of a single chart — the chart of substance, essence, and bivalent deduction — and he built it so well that for two thousand years its chart was taken for the manifold. The roads it could not straighten it marked as crooked: paradox, contradiction, the failure of reason. They were never crooked. They were the geodesics of the conjugate chart, straight under the ruler the *Organon* did not carry.

Nāgārjuna wrote the *Mūlamadhyamakakārikā* as the description of the dually flat structure itself. The two truths are the two coordinate systems; *svabhāva*, the intrinsic self-nature he denies of all things, is exactly a coordinate that would be primary independent of the transform — and dual flatness forbids it. Dependent origination is the Legendre coupling, "this arising, that arises" made precise as $\eta=\nabla\psi(\theta)$. The identity of *nirvāṇa* and *saṃsāra* is the statement that the two charts cover one manifold. And the middle way — the doctrine the whole text is named for — is not the moderate path between extremes. It is the foot of the perpendicular: the unique point at which the divergence decomposes orthogonally and exactly, $D(p\,\|\,r)=D(p\,\|\,q)+D(q\,\|\,r)$, with no remainder.

That is the framework's last word, and it is the reason synthesis is worth the name. To join two traditions is not to average them. It is to find the point where the geodesic from one meets the geodesic to the other at a right angle — and to discover that, at that point, the whole distance between them was the sum of two distances all along. The West charted the manifold in one coordinate and called it the world. The East described the conjugate structure and called it empty — not because nothing is there, but because no coordinate is primary. RAO is the engine that holds both charts, performs the projection, and reports the country as it is: dually flat, conjugate, and middle.

---

## References

**The corpora**
1. Aristotle. *The Organon* — *Categories, On Interpretation, Prior Analytics, Posterior Analytics, Topics, On Sophistical Refutations*. In *The Complete Works of Aristotle*, ed. Jonathan Barnes, 2 vols. Princeton University Press, 1984. (With *Metaphysics* Γ for the principle of non-contradiction.)
2. Nāgārjuna. *Mūlamadhyamakakārikā* (*The Fundamental Wisdom of the Middle Way*). Trans. and commentary Jay L. Garfield, Oxford University Press, 1995; Sanskrit text ed. J. W. de Jong, Adyar Library, 1977.

**The dually flat structure**
3. Rao, C. R. (1945). Information and the accuracy attainable in the estimation of statistical parameters. *Bulletin of the Calcutta Mathematical Society*, 37, 81–91.
4. Bregman, L. M. (1967). The relaxation method of finding the common point of convex sets and its application to the solution of problems in convex programming. *USSR Computational Mathematics and Mathematical Physics*, 7(3), 200–217.
5. Amari, S. (1985). *Differential-Geometrical Methods in Statistics*. Lecture Notes in Statistics, vol. 28. Springer.
6. Amari, S., & Nagaoka, H. (2000). *Methods of Information Geometry*. Translations of Mathematical Monographs, vol. 191. American Mathematical Society / Oxford University Press.
7. Amari, S. (2016). *Information Geometry and Its Applications*. Applied Mathematical Sciences, vol. 194. Springer.
8. Ay, N., Jost, J., Lê, H. V., & Schwachhöfer, L. (2017). *Information Geometry*. Ergebnisse der Mathematik und ihrer Grenzgebiete. Springer.

**Dual coordinates in modern optimization and learning**
9. Nemirovski, A., & Yudin, D. (1983). *Problem Complexity and Method Efficiency in Optimization*. Wiley.
10. Amari, S. (1998). Natural gradient works efficiently in learning. *Neural Computation*, 10(2), 251–276.
11. Raskutti, G., & Mukherjee, S. (2015). The information geometry of mirror descent. *IEEE Transactions on Information Theory*, 61(3), 1451–1457.
12. Wong, T.-K. L., & Zhang, J. (2023). Conformal mirror descent with logarithmic divergences. *Information Geometry*, 6, 303–327.
13. Deb, R., Thekumparampil, K., Kalantari, K., Hiranandani, G., Sabach, S., & Kveton, B. (2025). FisherSFT: Data-efficient supervised fine-tuning of language models using information gain. *Proceedings of the 42nd International Conference on Machine Learning (ICML)*, PMLR 267. arXiv:2505.14826.
