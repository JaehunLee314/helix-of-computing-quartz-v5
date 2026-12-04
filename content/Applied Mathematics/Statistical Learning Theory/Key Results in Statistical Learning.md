**Prerequisites:** [[Telescope Document]] (Telescope 0.4.1)

Every step answers one question: given accuracy $e$ and sample size $m$, how likely is a bad sample? The answer is the right-hand side of the `P` line. Watch which variables it mentions as the conditions loosen.

`Error`, `EmpError`, `Realizable`, `VersionSpace` and the six predicates of the theorem are defined same as the textbook. `P[S ~ D^m](phi)` is the probability that $\varphi$ holds for a sample $S$ of $m$ independent draws from $D$ (spec §15). As in any aggregate, $S$ is bound inside the brackets. In the formulas, $L_D(h)$ is `Error(D, h)`, $L_S(h)$ is `EmpError(S, h)` and $V_H(S)$ is `VersionSpace(H, S)`.

## Step 1. One $h$

```telescope
let fix X : Type
let fix D : Measure(X times Bool) where IsProbabilityMeasure(D)
let fix h : X -> Bool # S is bound inside P[...], so h cannot depend on it
let fix e : R where e > 0
let fix m : N where m >= 1
P[S ~ D^m](|EmpError(S, h) - Error(D, h)| > e)
  <= 2 * exp(-2 * e^2 * m) by ? # Hoeffding, UML Lemma 4.5
```

Note that the bound mentions only $e$ and $m$, not $D$ or $h$.

## Step 2. Bad $h$ chosen after seeing $S$

```telescope
let fix X : Type
# named mu, not P: a variable named P would hide the probability P[...]
let fix mu : Measure(X) where IsProbabilityMeasure(mu), NoAtoms(mu)
let D := Measure.map(lambda (x : X) { return (x, true) }, mu) # every label is 1
let fix m : N where m >= 1
P[S ~ D^m]({
  # 1 only on sample points; labels are ignored, which is fine because every label is 1
  let hS := lambda (x : X) -> Bool { return { let i : Fin(m) where S(i).1 = x; exists i } }
  # perfect on S, wrong almost everywhere
  EmpError(S, hS) = 0 and Error(D, hS) = 1
}) = 1 by ? # UML §2.2.1; mu has no atoms, so the m sample points have probability 0
```

For $h_S$ the bad-sample probability is $1$, for every $m$. $h_S$ is declared inside the event, below $S$, so it may depend on $S$. Step 1's bound only covers an $h$ fixed before $S$ is drawn, so we need a bound that covers every $h \in H$ at once.

From now on we use the following definition.

```telescope
# EmpError divides by m, so m carries the condition and every use owes m >= 1
def Representative<X : Type, m : N where m >= 1>(
  S : (X times Bool)^m,
  H : Set(X -> Bool),
  D : Measure(X times Bool),
  e : R
) {
  let fix h in H
  |EmpError(S, h) - Error(D, h)| <= e
}
```

## Step 3. Finite $H$

```telescope
let fix X : Type
let fix D : Measure(X times Bool) where IsProbabilityMeasure(D)
let fix H : Set(X -> Bool) where Finite(H), card(H) >= 1
let fix e : R where e > 0
let fix m : N where m >= 1
P[S ~ D^m](not Representative(S, H, D, e))
  <= 2 * card(H) * exp(-2 * e^2 * m) by ? # Step 1 for each h, added up: UML Corollary 4.6
```

Loosening $h$ to $H$ multiplies the bound by $|H|$. The bound still doesn't mention $D$, so one formula serves every distribution. This is what later lets a single sample size work without knowing $D$.

## Step 4. Infinite $H$: count behaviours

A finite set of points $C$ only sees what $H$ does on $C$. Restricting $H$ to $C$ gives at most $2^{|C|}$ functions, however large $H$ is. $\mathrm{Growth}$ counts them for the worst $C$ of size at most $m$. A larger $C$ never shows fewer behaviours, so this is the usual growth function whenever $X$ has at least $m$ points.

```telescope
# H seen only on C
def Restriction<X : Type>(H : Set(X -> Bool), C : Set(X) where Finite(C)) -> Set(C -> Bool) {
  return Set[h in H](lambda (c : C) { return h(c) })
}

# the most behaviours H shows on any at most m points
# sup owes a nonempty collection bounded above: C = emptyset always qualifies, and every value is at most 2^m
def Growth<X : Type>(H : Set(X -> Bool), m : N) -> N {
  return sup[C : Set(X) where Finite(C), card(C) <= m](card(Restriction(H, C)))
}
```

$\mathrm{Growth}(H, m) \le 2^m$ always holds, and for finite $H$, $\mathrm{Growth}(H, m) \le |H|$.

```telescope
let fix X : Type
let fix D : Measure(X times Bool) where IsProbabilityMeasure(D)
let fix H : Set(X -> Bool)
let fix e : R where e > 0
let fix m : N where m >= 1
# ghost sample: on 2m points, H acts like only Growth(H, 2m) functions
P[S ~ D^m](not Representative(S, H, D, e))
  <= 4 * Growth(H, 2 * m) * exp(-e^2 * m / 8) by ? # Vapnik and Chervonenkis 1971; UML Theorem 6.11
```

$|H|$ becomes $\mathrm{Growth}(H, 2m)$. The count can now grow with $m$, so the bound goes to $0$ only if the decay outruns it.

## Step 5. Finite VC dimension

$H$ shatters $C$ when it can produce every labelling of $C$. The VC dimension is the size of the largest set $H$ can shatter.

```telescope
# every labelling of C is produced by some h in H
def Shatters<X : Type>(H : Set(X -> Bool), C : Set(X) where Finite(C)) {
  card(Restriction(H, C)) = 2^card(C)
}

# N cup {infty}: VCdim(H) = infty when H shatters arbitrarily large sets
# sup is defined: C = emptyset is shattered, and N cup {infty} bounds every collection
def VCdim<X : Type>(H : Set(X -> Bool)) -> N cup {infty} {
  return sup[C : Set(X) where Finite(C), Shatters(H, C)](card(C))
}
```

So $\mathrm{Growth}(H, m) = 2^m$ for every $m \le \mathrm{VCdim}(H)$, and Sauer's lemma says the growth turns polynomial once $m$ passes it.

```telescope
let fix X : Type
let fix D : Measure(X times Bool) where IsProbabilityMeasure(D)
let fix d : N
let fix H : Set(X -> Bool) where VCdim(H) = d # compared in N cup {infty}, so VCdim(H) is finite
let fix e : R where e > 0
let fix m : N where m >= 1
P[S ~ D^m](not Representative(S, H, D, e))
  <= 4 * (2 * m + 1)^d * exp(-e^2 * m / 8) by {
  Growth(H, 2 * m) <= (2 * m + 1)^d by ? # Sauer's lemma, UML Lemma 6.10
  P[S ~ D^m](not Representative(S, H, D, e))
    <= 4 * Growth(H, 2 * m) * exp(-e^2 * m / 8) by ? # Step 4
    <= 4 * (2 * m + 1)^d * exp(-e^2 * m / 8)
}
```

A polynomial count against exponential decay, so the bound goes to $0$ and $d$ sets how long that takes.

## Step 6. All functions

```telescope
let fix X : Type where Infinite(X)
let H := Set[h : X -> Bool](h)
# Growth(H, 2m) = 4^m, so Step 4 gives 4 * 4^m * exp(-e^2 * m / 8)
#   = 4 * exp(m * (log(4) - e^2 / 8)), which grows with m: no information

# No Free Lunch: no better bound exists
let fix m : N where m >= 1
let fix A : (X times Bool)^m -> (X -> Bool)
let D : Measure(X times Bool) where
  IsProbabilityMeasure(D),
  P[S ~ D^m](Error(D, A(S)) >= 1/8) >= 1/7
exists D by ? # No-Free-Lunch, UML Theorem 5.1
```

At $e = 1/8$, the failure probability stays at least $1/7$, for every $m$ and every algorithm. Here $D$ is a witness chosen after $m$ and $A$, so it may depend on both.

## Step 7. Realizable $D$

```telescope
let fix X : Type
let fix H : Set(X -> Bool) where Finite(H), card(H) >= 1
# D moved below H: Realizable(H, D) mentions H, so H must come first
# both lines are fixed, so the move changes nothing else
let fix D : Measure(X times Bool) where IsProbabilityMeasure(D), Realizable(H, D)
let fix e : R where 0 < e < 1
let fix m : N where m >= 1
# one bad h survives m draws with probability (1 - e)^m <= exp(-e m)
P[S ~ D^m]({ let h in VersionSpace(H, S) where Error(D, h) > e; exists h })
  <= card(H) * exp(-e * m) by ? # UML Corollary 2.3
```

Tightening $D$ to realizable ones changes the exponent from $e^2$ to $e$.

## The Theorem

```telescope
let fix X : Type
# H nonempty: otherwise UniformConvergence(H) holds vacuously but no ERM rule exists
let fix H : Set(X -> Bool) where { let h0 in H; exists h0 }
# a chain of iff: every item is equivalent to every other
UniformConvergence(H) iff ERMLearnsAgnostic(H) iff AgnosticPACLearnable(H)
  iff PACLearnable(H) iff ERMLearnsPAC(H) iff FiniteVCdim(H)
```

| Step | condition | bound | $\to 0$ as $m$ grows? |
|---|---|---|---|
| 1 | one $h$ | $2e^{-2e^2 m}$ | yes |
| 3 | finite $H$ | $2\lvert H\rvert e^{-2e^2 m}$ | yes |
| 4 | any $H$ | $4\,\mathrm{Growth}(H, 2m)\,e^{-e^2 m/8}$ | depends on $\mathrm{Growth}$ |
| 5 | $\mathrm{VCdim}(H) = d$ | $4(2m+1)^d e^{-e^2 m/8}$ | yes |
| 6 | all functions | at least $1/7$ at $e = 1/8$ | no |
| 7 | realizable $D$, finite $H$ | $\lvert H\rvert e^{-em}$ | yes, faster |

## References

**Step 1.** Ref: UML ch. 4 "Learning via Uniform Convergence", Lemma 4.5 (Hoeffding's Inequality).

**Step 2.** Ref: UML ch. 2 "A Gentle Start", §2.2.1 "Something May Go Wrong – Overfitting".
`Representative`: UML ch. 4, Definition 4.1 ($\epsilon$-representative sample).

**Step 3.** Ref: UML ch. 4, §4.2 "Finite Classes Are Agnostic PAC Learnable" (union bound + Lemma 4.5), Corollary 4.6.

**Step 4.** `Restriction`: UML ch. 6 "The VC-Dimension", Definition 6.2 (restriction of $H$ to $C$). `Growth`: Definition 6.9 (Growth Function).
Bound: Vapnik & Chervonenkis (1971), "On the Uniform Convergence of Relative Frequencies of Events to Their Probabilities". UML proves the same idea in expectation form instead: §6.5.2, Theorem 6.11.

**Step 5.** Ref: UML ch. 6 "The VC-Dimension": Definition 6.3 (Shattering), Definition 6.5 (VC-dimension), and §6.5.1, Lemma 6.10 (Sauer–Shelah–Perles). The bound $(2m+1)^d$ is a looser form of Lemma 6.10, since

$$
\sum_{i=0}^{d} \binom{2m}{i} \le (2m + 1)^d.
$$

**Step 6.** Ref: UML ch. 5 "The Bias-Complexity Tradeoff", Theorem 5.1 (No-Free-Lunch) and Corollary 5.2. $\mathrm{Growth}(H, m) = 2^m$: every $C$ is shattered (Definition 6.3).

**Step 7.** Ref: UML ch. 2, §2.3.1 "Finite Hypothesis Classes", Corollary 2.3. The step $(1 - e)^m \le e^{-em}$ is in its proof.

**The Theorem.** Ref: UML ch. 6, §6.4, Theorem 6.7 (The Fundamental Theorem of Statistical Learning). Theorem 6.8 is the quantitative version.
