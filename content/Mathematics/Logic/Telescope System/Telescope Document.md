*Telescope 0.3.0*
## Introduction

Telescope is a language for stating mathematics so that people can read it and Lean can check it. It has two purposes.

**Stating mathematics clearly.** Mathematics stands on a solid foundation, but its texts are sometimes hard to read, because much of the meaning sits in context that the reader must rebuild: which variables are fixed, what depends on what, which hypotheses are in force. Programming has learned to manage context at scale, with scope, functions and separation of concerns. Telescope brings those tools to mathematics, borrowing from type theory, category theory and Lean on one side and from Python on the other. A textbook theorem written in Telescope still reads as mathematics, with its context written down.

**Readable formalization.** Lean checks mathematics well, but writing it means learning its type theory and tactics, and a Lean proof written by an AI is hard to follow. Telescope is a higher-level language over Lean: easier to write and read, and compiled to Lean, which stays the ground truth.

Part I is the language, for stating mathematics. Part II is the proof layer, for proving it. The appendix connects both to their theory and to Lean. The reader is assumed to know some programming, type theory, classical logic and undergraduate mathematics. Nothing here has been compiled yet.

# Part I. The language

## 1. Stating, step by step

Each step adds one idea, shown on a proposition worth stating.

### 1.1 Variables and conditions: $\sqrt{2}$

```telescope
let x : R # an arrow from x to every real number
x^2 = 2 # a condition: only the arrows to √2 and −√2 are kept
exists x # true: some arrow is left
```

```telescope
let x : Q
x^2 = 2
not exists x # true: no rational arrow is left, so √2 is irrational
```

Each line is a **statement**, as in a program, and `;` separates statements written on one line, so the first block is also `let x : R; x^2 = 2; exists x`. `let` introduces a variable with its type, a judgement the type checker settles. Picture x with an arrow to every value it may take. A proposition about x is a **condition**: it keeps only the arrows along which it holds, so it never fails, it narrows. `exists x` and `not exists x` are claims: some arrow is left, or none is.

### 1.2 Closed variables: is every prime odd?

```telescope
let p : N
Prime(p)
fix p # p is closed: its arrows can no longer change
p mod 2 = 1 # false: the arrow p → 2 is left
```

`fix p` **closes** p. From here on no statement can remove its arrows, so a proposition about closed variables becomes an **assertion**: it must hold along every arrow. This one fails at $p \to 2$. The condition `p != 2`, written before `fix`, makes it true: $\forall p.\ \mathrm{Prime}(p) \land p \neq 2 \to p \text{ odd}$. The usual way to write that is `let fix p : N where Prime(p), p != 2`, which is sugar: `let fix x : T where C` is `let x : T; C; fix x`, and `,` separates conditions. A line that ends in `where` or `,` continues on the next, so a long list of conditions takes one indented line each, and the statement ends with the last one. Closing claims nothing about existence; with no arrows left, every assertion holds.

### 1.3 Order is meaning: infinitely many primes

```telescope
let fix n : N
let p : N where p > n, Prime(p)
exists p # true: Euclid
```

```telescope
let p : N where Prime(p)
let fix n : N
p > n
exists p # false: no prime exceeds every n
```

The two blocks differ only in order, and the order of introduction is the order of choice. It helps to picture a game: closed variables are the opponent's moves, open ones are ours, and each move sees only the moves before it. In the first block the opponent chooses n and we answer with a prime above it, so every arrow of n keeps arrows of p: $\forall n\, \exists p.\ p > n \land \mathrm{Prime}(p)$, Euclid's theorem. In the second we must choose p before n is chosen, so `p > n` keeps only the primes that beat every n, and none is left: $\exists p\, \forall n.\ p > n$ is false. A condition removes our choices, never the opponent's.

### 1.4 Blocks: the $\varepsilon$-$\delta$ limit

```telescope
let fix f : R -> R
let fix a, L : R
let fix e : R where e > 0
let d : R where d > 0
{ let fix x : R where 0 < |x - a| < d; |f(x) - L| < e }
exists d
```

Braces make a **block**: statements of its own that form one proposition, with variables that live only inside it. This block mentions d, the only open variable, so it is a condition on d. It keeps the d's that win whatever x the opponent picks inside, and since d is picked seeing e but not x, the result says that f tends to L at a:

$$
\forall e > 0\ \exists d > 0\ \forall x\ \bigl(0 < |x - a| < d \to |f(x) - L| < e\bigr)
$$

Section 3 turns it into a function of f, a and L.

Moving one line changes the proposition, as moving words would in a textbook:

```telescope
# f is continuous
let fix f : R -> R
let fix x : R
let fix e : R where e > 0
let d : R where d > 0
{ let fix y : R where |x - y| < d; |f(x) - f(y)| < e }
exists d
```

```telescope
# f is uniformly continuous
let fix f : R -> R
let fix e : R where e > 0
let d : R where d > 0
{ let fix x, y : R where |x - y| < d; |f(x) - f(y)| < e }
exists d
```

In the first, x is picked before d, so d may depend on x. In the second, x comes after d, so one d must serve every x.

### 1.5 Counting: in exactly one way

```telescope
let fix p : N where Prime(p), p mod 4 = 1
let a, b : N where a <= b, p = a^2 + b^2
unique a, b # Fermat: in exactly one way
```

`unique` claims that exactly one arrow is left for each arrow of what is closed above, and `a <= b` removes the swap.

## 2. Two more rules

**Unlinked variables are judged apart.** Variables share arrows only through a statement that mentions them together, or a type or range that names another variable. Until then each keeps its own, and a line is judged on the variables it touches:

```telescope
let y : N where y < 0 # no value is left
let fix x : N
x < 0 # false: x is judged alone, so y's empty range does not matter
```

**Statements are judged one at a time, in order.** `A; B`, `A, B`, and a top-level `A and B` are the same: statement A, then statement B. With x closed and y open, `x < 2, y >= 0` is the assertion `x < 2` followed by a condition on y, so a conjunction cannot hide an assertion inside a condition.

## 3. Functions

Section 1.4 stated the limit for one closed f, a and L. To state it for any, turn the block into a function. A block is one already: at its core, `{ S }` is `(lambda () { S })()`, a lambda with no parameters run at once, whose closure is the context around it. Moving the closed variables into parameters makes that context explicit:

```telescope
lambda (f : R -> R, a : R, L : R) {
  let fix e : R where e > 0
  let d : R where d > 0
  { let fix x : R where 0 < |x - a| < d; |f(x) - L| < e }
  exists d
}
```

Applying it substitutes the arguments. `:=` names it, and is itself sugar for `let x where x = t; fix x`: a closed variable with one arrow, so a definition is a constant, and a wrong fact about it fails. `x : T := t` gives it a type and is `let x : T where x = t; fix x`. `def` is the usual way to write the whole:

```telescope
Limit := lambda (f : R -> R, a : R, L : R) { … }
# is
let Limit where Limit = lambda (f : R -> R, a : R, L : R) { … }; fix Limit
# and is written
def Limit(f : R -> R, a : R, L : R) { … }
```

Examples from here on use `def`, which reads like Python. A function into propositions is a predicate:

```telescope
def Prime(p : N) {
  p > 1
  { let fix d : N where divides(d, p); d = 1 or d = p }
}
```

`Prime(1)` is false. A block with `return` gives a value instead, at most one for each context, and it is defined where it gives one:

```telescope
def sqrt(x : R) -> R {
  let y : R where y >= 0, y^2 = x
  return y
}
```

For $x \ge 0$ exactly one y is left. For $x < 0$ none is, so `sqrt(t)` is undefined there, and every use of it carries the obligation $t \ge 0$; `1/x` needing `x != 0` is the same rule. Several values would make it ill-defined, so `return y` owes at most one y for each value of the context. A block without `return` always gives exactly one proposition, so it owes nothing.

Parameters in angle brackets are the ones the other parameters depend on, usually types, and they are inferred where the function is used:

```telescope
def Surjective<A : Type, B : Type>(f : A -> B) {
  let fix b : B
  let a : A where f(a) = b
  exists a
}
```

`Surjective(f)` reads A and B off the type of f, as Lean's implicit arguments `{A : Type}` do.

A block is a proposition, so it can also be a hypothesis after `where`, or an operand of `not`, `and`, `or`, `if … then …` and `iff`, tightest first. Chains expand pair by pair, as `0 < e < 1` does in Python. Statements that build the context, `let`, `fix`, `:=` and `def`, are judgements for the type checker; every other statement is a proposition.

## 4. Aggregates, sets, types and numbers

### 4.1 Aggregates

Some functions use all of a variable's values at once. Square brackets open a fresh context for them:

```telescope
sum[i in 1...n](i^2) # 1² + 2² + … + n²
Set[x : R where x^2 < 2](x) # the set of x with x² < 2
Set[a in A](f(a)) # the image of A under f
card(Set[s : Perm(Fin(n)) where Derangement(s)](s))
```

`B[x in S where C](t)` is B applied to the family of values of `{ let x in S; C; return t }`, one per point of the context: a multiset for `sum` and `prod`, a set for `Set` and `range`. The variable is bound, invisible outside the brackets and not a move in the game, like the loop variable of `[t for x in S if C]`, so with n closed, `2 * sum[i in 1...n](i) = n * (n + 1)` is an assertion about n alone. `sum` and `prod` count once per point of the context, so `sum[x in -1...1](x^2)` is 2. Common aggregates are `range`, `Set`, `card`, `sum`, `prod`, `inf` and `sup`, and `a...b` is the integers from a to b.

### 4.2 Sets

A set is a function to `Prop`: `Set(A)` is `A -> Prop`, and `x in S` means `S(x)`. `let x in S` is `let x : T; x in S` for a set S of elements of T. `Finset(A)` is the finite subsets, and `Finset[a, b]` is `Finset[x : X where x = a or x = b](x)`, with X the type of a and b, so repeats collapse and it owes nothing; `Set[a, b]` works the same way.

A Finset is cast to a Set where a Set is expected. A value of a set used as a type is an element of the larger type: for `C : Finset(X)` and `c : C`, c is an X wherever an X is expected.

### 4.3 Types

`Prop` is the type of propositions and `Type` the type of types. `Bool` has `true` and `false`, and a proposition becomes a Bool where a Bool is expected, through function results too: an `A -> Prop` becomes an `A -> Bool`, so `(lambda (x : R) { x < a }) : R -> Bool` is a classifier. The other way, a Bool b used as a proposition means `b = true`. An ascription `(t : T)` or `x : T := t` makes T expected inside t, a lambda's body included.

`A -> B` groups to the right, and a dependent function type names its argument, `(m : N) -> R^m`. Parameters curry, as in Lean: `def f(a : A, b : B) -> T` has type `A -> B -> T`, `f(a, b)` is the usual spelling of `f(a)(b)`, and `f(a)` alone is partial application. `A × B` has components `z.1` and `z.2`, and `(a, b)` builds a pair. `A^n` is `Fin(n) -> A`, so an entry is an application `v(i)`, and a matrix is a tuple of rows, `M : (R^n)^m`.

### 4.4 Numbers

$N \subset Z \subset Q \subset R \subset C$, cast upward automatically, and N is also cast to `ENat`, as in Lean. Types are never guessed: where nothing determines one, write it, as in `(card(S) : Q) / card(W)`. Arithmetic is `+ - * / ^`, `mod`, `|x|` and `divides(a, b)`, with `^` tightest. `/` is not defined on N or Z, and `a - b` on N needs `b <= a`.

### 4.5 Library names

A name not defined in the file refers to mathlib and is written to look like mathlib's: `Fin(n)`, `Perm(A)`, `Finite(A)`, `gcd`, `exp`, `Continuous`, `Measure(X)`.

## 5. Examples

Each example is its own file, with the definitions above in scope.

**From draft to Telescope.** A snippet marked `# pseudo telescope` is a draft that settles the order before the details. Making each line precise turns it into a definition and a proposition. The boundedness theorem:

```telescope
# pseudo telescope
let fix f where f is continuous on [a, b]
let M where |f(x)| <= M for all x in [a, b]
exists M
```

```telescope
def Bounded(f : R -> R, a : R, b : R) {
  let M : R
  { let fix x : R where a <= x <= b; |f(x)| <= M }
  exists M
}
let fix a, b : R where a <= b
let fix f : R -> R where ContinuousOn(f, Set[x : R where a <= x <= b](x))
Bounded(f, a, b)
```

**Cantor.** No map from A onto its power set, and every sequence of reals misses a real:

```telescope
let fix A : Type
let f : A -> Set(A) where Surjective(f)
not exists f
```

```telescope
let fix s : N -> R
let x : R where { let fix n : N; s(n) != x }
exists x
```

**Goldbach's conjecture**, which nobody has proved, is as easy to state:

```telescope
let fix n : N where n >= 2
let p, q : N where Prime(p), Prime(q), p + q = 2 * n
exists p, q
```

**Bolzano–Weierstrass.** `exists phi, L` asks for a subsequence and its limit together. SeqLimit is the limit of a sequence, with its inner proposition named Tail so that proofs can cite it (section 10):

```telescope
def Tail(s : N -> R, L : R, e : R, K : N) {
  let fix n : N where n >= K
  |s(n) - L| < e
}
def SeqLimit(s : N -> R, L : R) {
  let fix e : R where e > 0
  let K : N where Tail(s, L, e, K)
  exists K
}
def BoundedSeq(s : N -> R) {
  let M : R
  { let fix n : N; |s(n)| <= M }
  exists M
}
let fix s : N -> R where BoundedSeq(s)
let phi : N -> N where { let fix m, n : N where m < n; phi(m) < phi(n) }
let L : R where SeqLimit(lambda (n : N) { return s(phi(n)) }, L)
exists phi, L
```

**Zorn's lemma.** A hypothesis that is itself a $\forall\exists$ proposition is a block after `where`:

```telescope
def HasUpperBound<X : Type>(le : X -> X -> Prop, C : Set(X)) {
  let u : X
  { let fix c in C; le(c, u) }
  exists u
}
let fix X : Type
let fix le : X -> X -> Prop where
  PartialOrder(le),
  {
    let fix C : Set(X) where Chain(le, C)
    HasUpperBound(le, C)
  }
let m : X where { let fix y : X where le(m, y); y = m }
exists m
```

**The mean value theorem**, with the derivative as a limit of a partial lambda, which is never used at $h = 0$ because Limit only looks where $0 < |h|$:

```telescope
def HasDeriv(f : R -> R, x : R, L : R) {
  Limit(lambda (h : R) { return (f(x + h) - f(x))/h }, 0, L)
}
def Differentiable(f : R -> R, x : R) {
  let L : R where HasDeriv(f, x, L)
  exists L
}
let fix a, b : R where a < b
let fix f : R -> R where
  Continuous(f),
  { let fix x : R where a < x < b; Differentiable(f, x) }
let c : R where a < c < b, HasDeriv(f, c, (f(b) - f(a))/(b - a))
exists c
```

**A graph is connected** when any two vertices are joined by a path, a tuple of vertices introduced after its endpoints, so it may depend on them:

```telescope
def Connected<V : Type>(E : V -> V -> Prop) {
  let fix u, w : V
  let k : N
  let p : V^(k + 1) where
    p(0) = u, p(k) = w,
    # i and i + 1 in Fin(k + 1)
    { let fix i : Fin(k); E(p(castSucc(i)), p(succ(i))) }
  exists k, p
}
```

**Probability**, as measure theory. Prob and Integral are ordinary definitions over mathlib, written once here; the union bound below reuses Prob. Markov's inequality assumes X integrable, since Lean's integral of a non-integrable X is 0:

```telescope
def Prob<W : Type>(P : Measure(W), S : Set(W)) -> R {
  return toReal(P(S)) # mathlib's measure is in [0, ∞]; read it in R
}
def Integral<W : Type>(P : Measure(W), X : W -> R) -> R {
  return integral(P, X) # mathlib's ∫ w, X w ∂P
}

let fix W : Type
let fix P : Measure(W) where IsProbabilityMeasure(P)
let fix X : W -> R where
  Measurable(X),
  Integrable(X, P),
  { let fix w : W; X(w) >= 0 }
let fix t : R where t > 0
Prob(P, Set[w : W where X(w) >= t](w)) <= Integral(P, X) / t
```

`Prob[S ~ D^m](φ)` is the probability that $\varphi$ holds for a sample S of m independent draws from D. It is sugar for Prob over the product measure, and later versions give the details:

```telescope
let fix X : Type
let fix D : Measure(X) where IsProbabilityMeasure(D)
let fix m : N
let fix A : Set(X) where MeasurableSet(A)
Prob[S ~ D^m]({ let fix i : Fin(m); S(i) in A }) = Prob(D, A)^m # every draw lands in A
```

**Propositional logic** needs nothing new. Atoms are variables of type `Prop`, with arrows to true and false. On an island, knights always tell the truth and knaves always lie; A says "B is a knave", and B says "we are the same kind":

```telescope
let A, B : Prop # A: "A is a knight"
A iff not B # what A says holds exactly when A is a knight
B iff (A iff B)
unique A, B # the island has exactly one reading
fix A, B
A and not B # A is the knight
```

Premises are conditions, so `exists A, B` says they are consistent and `not exists A, B` that they are not. Premises, then `fix` and a conclusion, is an entailment, and `let fix A : Prop; A or not A` is a tautology. Order still matters: `let fix A : Prop; let B : Prop; B iff not A; exists B` is $\forall A\, \exists B$, the game of quantified Boolean formulas.

**Equal in logic, not in meaning.** Statements are judged one at a time (section 2), so two lines that logic calls equal can mean different things:

```telescope
let fix x : N
let y : Z
x < 2, y >= 0 # asserts x < 2, then narrows y
not (x >= 2 or y < 0) # one condition on y, which never fails, even at x = 5
```

**Set operations** use mathlib's names as functions, `union(A, B)`, `inter(A, B)`, `subset(A, B)` and `compl(A)`, until user infix arrives (section 12). The union bound:

```telescope
let fix W : Type
let fix P : Measure(W) where IsProbabilityMeasure(P)
let fix A, B : Set(W) where MeasurableSet(A), MeasurableSet(B)
Prob(P, union(A, B)) <= Prob(P, A) + Prob(P, B) # union(A, B) is A ∪ B
```

**Algebra, unbundled.** Until structures arrive (section 12), a group is its operations passed as parameters, so its theorems are not mathlib's:

```telescope
def Group<G : Type>(mul : G -> G -> G, one : G, inv : G -> G) {
  { let fix a, b, c : G; mul(mul(a, b), c) = mul(a, mul(b, c)) }
  { let fix a : G; mul(one, a) = a, mul(inv(a), a) = one }
}
let fix G : Type
let fix mul : G -> G -> G
let fix one : G
let fix inv : G -> G where Group(mul, one, inv)
{ let fix a : G; mul(a, inv(a)) = one } # a left inverse is also a right one
```

# Part II. Proofs

## 6. A first proof

`P by p` says that p proves P. A proof is a block after `by`, and it sees everything above it. The prime of 1.2:

```telescope
let fix p : N where Prime(p), p != 2
p mod 2 = 1 by {
  if p mod 2 != 1 then { # != is not (=)
    divides(2, p) # p mod 2 = 0
    2 = 1 or 2 = p by Prime(p) with 2 for d
    absurd # neither: 2 != 1, and p != 2
  }
}
```

Three rules read it. **Every statement is a fact** that must follow from the lines above it, conditions included. **A statement with no reason must follow in one obvious step**, which Lean's automation tries; one that needs more says why with `by`, here citing Prime with 2 for d. **A statement starting with a relation continues the chain above it**, and the chain proves its first term against its last. The `if … then { …; absurd }` shape is section 7.

A proof block is the one block that continues its goal's context, so it makes the goal's moves: it fixes the goal's variables and answers its open ones. Its assertions are checked rather than claimed; outside a proof, an assertion with no `by` is stated without proof, as in Part I. The layer's keywords are `by`, `with … for`, `case`, `use … for`, `absurd`, `unfold`, `induction`, `library`, `lean` and `?`; everything else is Part I.

## 7. Proofs follow the goal

The goal is the proposition before `by`. Its shape says the next step, and each step changes the goal:

| The goal says | The proof writes | Textbook |
| --- | --- | --- |
| `fix x`, or a block `{ let fix x …; φ }` | `fix x`: its conditions become facts | "Let x be arbitrary" |
| `exists x` | `use t for x`: x's conditions at t become obligations | "Take $x = t$" |
| `not exists x` | `fix x`, then reach `absurd` | "Suppose there were one" |
| `unique x` | `use t for x`, then `fix` any other and show it equals t | "It exists, and any two agree" |
| `if A then B` | `if A then { …; B }` | "Assume A" |
| `A iff B` | `if A then { … }` and `if B then { … }` | "Both directions" |
| anything | `case P then { … }`, `case Q then { … }` | "In the first case" |
| anything | `if not G then { …; absurd }` | "Suppose not" |
| a term named in the goal, `y := t` | nothing: y is a constant of the goal's context, so the proof uses it by name | "where y is …" |

In the game of section 1.3, a proof is our winning strategy. `fix x` takes the opponent's move, so what follows must hold for any arrow of x, of which there may be none. `use t for x` is our move, the witness. `if K then` keeps the arrows where K holds, `case` splits them, and `absurd` says the whole context has no arrows left, so it closes any goal. It is not a proposition, so no factor rule applies to it. It is proved by citing a fact and its negation, `absurd by P, not P` as Lean's `absurd h hn`, or bare when obvious. A step sees through definitions: for the goal `Surjective(f)`, `fix b` works on its body.

`if K then { … }` proves `if K then` its last line, and with `absurd` last it proves `not K`; `if not P then { …; absurd }` proves P, which is where classical logic enters. A run of `case` blocks is one case split, and the checker confirms that the conditions cover every possibility:

```telescope
let fix x : R
x <= |x| by {
  case x >= 0 then { |x| = x }
  case x < 0 then { x < 0 <= |x| }
}
```

**Cantor's theorem.** The goal is `not exists f`, so the proof takes any surjective f and reaches `absurd`:

```telescope
let fix A : Type
let f : A -> Set(A) where Surjective(f)
not exists f by {
  fix f # Surjective(f) is now a fact
  D := Set[a : A where not (a in f(a))](a) # the diagonal set
  let fix d : A where f(d) = D; exists d by Surjective(f) with D for b
  d in D iff not (d in f(d)) by unfold D
    iff not (d in D) by d
  absurd # d in D iff not (d in D)
}
```

`let fix d : A where f(d) = D; exists d by …` is $\exists$-elimination in Part I's own terms: take any d with $f(d) = D$, and show there is one. The `exists` statement is what lets facts about d serve a goal that does not mention d.

**The diagonal argument.** Every sequence of binary sequences misses one. The goal is `exists x`, so the proof gives x and checks it. The proposition and its proof are named, as section 9 explains; the witness may also come last, since the goal is checked at the end of the block:

```telescope
def Diagonal {
  let fix s : N -> (N -> Bool)
  let x : N -> Bool where { let fix n : N; s(n) != x }
  exists x
}
def diagonal : Diagonal by {
  fix s
  use lambda (n : N) { return not s(n)(n) } for x # the witness
  fix n # the goal is now s(n) != x
  s(n)(n) != x(n) by x
  s(n) != x # they differ at n
}
```

## 8. Using facts

The goal says what to do next; the facts say what you have. Facts are everything above: conditions, earlier lines and definitions, and named proofs anywhere in the file: citing a proof before it is written is safe, because proofs do not change meaning and citations may not go in a circle.

| A fact says | Use it with | Textbook |
| --- | --- | --- |
| `exists x where P` | `let fix x where P; exists x by fact` | "Let x be such an element" |
| `{ let fix x …; φ }` | `by fact with t for x`, or just `by fact` | "Applying it to t" |
| `A or B` | `case A then { … }`, `case B then { … }` | "In the first case" |
| `if A then B`, and A | write B |  |
| `P`, and `not P` | `absurd by P, not P`, which closes any goal | "A contradiction" |

**` with ** `**`t for x`** uses a block fact at t, naming the variable, so order does not matter and omitted variables are inferred; the fact's condition at t becomes an obligation. **Citing** a name cites what is known about it: `by unfold D` unfolds D, and `by d` cites d's condition. Any other fact is cited by restating it, which stays short when its proposition has a name; so name the inner proposition of a definition whose witness proofs will take, as Tail in section 5. A fact about variables not linked to the goal cannot be cited, since an empty unrelated variable would prove anything (section 11).

**Induction.** `P(n) by induction n { … }` turns the goal into "P(0), and for every k, if P(k) then P(k + 1)":

```telescope
def SumFormula(n : N) { 2 * sum[i in 1...n](i) = n * (n + 1) }

let fix n : N
SumFormula(n) by induction n {
  SumFormula(0) # both sides are 0
  fix k
  if SumFormula(k) then { # 1...k+1 is 1...(k+1)
    2 * sum[i in 1...k+1](i) = 2 * sum[i in 1...k](i) + 2 * (k + 1)
      = k * (k + 1) + 2 * (k + 1) by SumFormula(k)
      = (k + 1) * (k + 2) by lean { ring }
    SumFormula(k + 1)
  }
}
```

The motive need not be named: it is the goal with n abstracted, so `2^n >= n + 1 by induction n { … }` reads the same way.

`induction` keeps one meaning, induction on how the object is built. On a Finset, `P(S) by induction S` follows Lean's `Finset.induction`: P of the empty set, then for any a not in S, if P(S) then P(insert(a, S)).

**Reasons.** After `by` come facts and names, or a reason word:

| Reason | Means | Lean |
| --- | --- | --- |
| `by induction n` | Induction on n | `induction n with …` |
| `by library` | A mathlib lemma does the step, found by search or an LLM; a comment names it | `exact?` |
| `by lean { tac }` | Run this tactic for one step | `tac` |
| `by ?` | A known gap: reported, and checked everywhere else; a comment names a textbook source that mathlib lacks, `by ? # UML Lemma 4.5` | `sorry` |

`P by ?` also states an unchecked truth that later lines may use. A working hypothesis for a whole file is a guarded block, `if K then { … }`, so every result carries K visibly.

## 9. Larger proofs

**Theorems.** A theorem is a named proposition and a proof of it, both `def`s, the proof being an element of the proposition:

```telescope
def Lemma { … } # the proposition
def lemma : Lemma by { … } # the proof
```

The proof's goal is the whole proposition, so it starts by fixing its variables. `by Lemma` finds a proof by restating it, so naming the proof is optional. Inside a proof, `def Name : P by { … }` sees what is fixed and proved above it, and may be cited before it is written, so the main argument can come first; citations must not go in a circle. A line may also be a block with its own reason, a fact from then on.

A block can stand as the proposition itself, with no name for it: `def addZero : { let fix n : N; n + 0 = n } by ?`.

**The obligation of `return`.** A function that returns a variable owes at most one value. For y with $y - 3 = x$, any two agree:

```telescope
{ let fix x : R; let fix y, y2 : R where y - 3 = x, y2 - 3 = x; y = y2 } by {
  fix x, y, y2
  y = x + 3 = y2 # any two agree
}
```

**Outlines.** With `by ?`, a long proof can be written top-down as a file that already compiles, each gap a later piece of work. A chained `iff` is proved by implications that let every item reach every other, and the checker confirms that they do:

```telescope
A iff B iff C by {
  if A then B by lemmaAB
  if B then C by ?
  if C then A by ?
}
```

## 10. Examples

**Euclid**, the proposition of 1.3. A contradiction inside a guarded block, and the witness given last:

```telescope
let fix n : N
let p : N where p > n, Prime(p)
exists p by {
  M := factorial(n) + 1
  let fix q : N where Prime(q), divides(q, M); exists q by library # M >= 2 has a prime factor
  if q <= n then {
    divides(q, factorial(n)) by library # 2 <= q <= n
    divides(q, 1) # q divides M and n!
    absurd by Prime(q) # q > 1 cannot divide 1
  }
  q > n
  use q for p # the witness
}
```

**$\sqrt{2}$ is irrational**, as 1.1 with $x = p/q$:

```telescope
let p, q : N where q >= 1, p^2 = 2 * q^2
not exists p, q by {
  fix p, q
  g := gcd(p, q)
  let fix a, b : N where
    p = g * a,
    q = g * b,
    Coprime(a, b)
  exists a, b by library
  a^2 = 2 * b^2 # cancel g^2, which is not 0 since q >= 1
  divides(2, a) by library # 2 divides a^2, and 2 is prime
  let fix c : N where a = 2 * c; exists c by divides(2, a)
  b^2 = 2 * c^2
  divides(2, b) by library
  absurd by Coprime(a, b) # 2 divides both a and b
}
```

"Obvious" means obvious to the checker: cancelling $g^2$ needs $g \neq 0$, so if the checker misses it, add a line or `by lean { … }`.

**Both directions.** A step sees through a definition, so the goal of `Even(n^2) by { … }` is the body of Even at $n^2$, and `use 2 * j^2 for k` answers it:

```telescope
def Even(n : N) { let k : N where n = 2 * k; exists k }

let fix n : N
Even(n^2) iff Even(n) by {
  if Even(n) then {
    let fix j : N where n = 2 * j; exists j by Even(n)
    Even(n^2) by { use 2 * j^2 for k }
  }
  if Even(n^2) then {
    if not Even(n) then {
      let fix j : N where n = 2 * j + 1; exists j by library # n is odd
      n^2 = 2 * (2 * j^2 + 2 * j) + 1
      not Even(n^2) by library
      absurd by Even(n^2), not Even(n^2)
    }
    Even(n)
  }
}
```

**The limit of a sum.** The proof's line order is the proposition's: e is fixed before the witness K, so K may depend on e, and n after it, so one K serves every n:

```telescope
# Tail and SeqLimit as in section 5
let fix s, t : N -> R
let fix L, M : R where SeqLimit(s, L), SeqLimit(t, M)
SeqLimit(lambda (n : N) { return s(n) + t(n) }, L + M) by {
  fix e
  let fix K1 : N where Tail(s, L, e/2, K1); exists K1 by SeqLimit(s, L) with e/2 for e
  let fix K2 : N where Tail(t, M, e/2, K2); exists K2 by SeqLimit(t, M) with e/2 for e
  use max(K1, K2) for K # the witness
  fix n
  |s(n) + t(n) - (L + M)| <= |s(n) - L| + |t(n) - M|
    < e/2 + e/2 by Tail(s, L, e/2, K1), Tail(t, M, e/2, K2)
    = e
}
```

**R is uncountable**, the second Cantor proposition of section 5, reduced to the diagonal argument through an injection of binary sequences into R:

```telescope
let fix s : N -> R
let x : R where { let fix n : N; s(n) != x }
exists x by {
  let fix g : (N -> Bool) -> R where Injective(g); exists g by library # bits as ternary digits
  G := Set[b : N -> Bool](g(b))
  let fix t : N -> (N -> Bool) where
    { let fix n : N where s(n) in G; g(t(n)) = s(n) }
  exists t by library
  let fix b : N -> Bool where { let fix n : N; t(n) != b }
  exists b by Diagonal with t for s
  use g(b) for x
  fix n
  if s(n) = g(b) then {
    s(n) in G by unfold G
    t(n) = b by Injective(g)
    absurd by t(n) = b, t(n) != b
  }
}
```

**Pushing `not` through a block** is one obvious step, so the witnesses come straight out of `not Injective(f)`:

```telescope
let fix A, B : Type
let fix f : A -> B where not Injective(f)
let x, y : A where f(x) = f(y), x != y
exists x, y by not Injective(f) # not { let fix x; P } is { let x; not P; exists x }
```

**A textbook gap.** A step that mathlib lacks is `by ?` with its source in a comment, and compiles to `sorry`. SauerBound is a definition stating the lemma, not shown:

```telescope
let fix X : Type
let fix H : Set(X -> Bool)
let fix C : Finset(X)
SauerBound(H, C) by ? # Sauer's lemma, UML Lemma 6.10
```

# Appendix

## 11. Under the hood

**Contexts and factors.** The lines written so far form the context $\Gamma$, and a block says $\Gamma \vdash \varphi$. $\Gamma$ is a telescope in de Bruijn's sense: each type may mention the variables before it. Variables linked by a joint proposition or a dependent type generate their values together. Label each combination, so that each linked group has its own set of labels $\Omega$, an iterated $\Sigma$-type, and each variable is a map $\Omega \to A$, a generalised element in category theory or a random variable on a sample space. An arrow $x \to a$ is the substitution $[x := a]$. An assertion $\varphi$ is checked in its own factor, $\Gamma_C \vdash \varphi$. Weakening gives $\Gamma \vdash \varphi$ from it, but not the converse: strengthening drops a hypothesis only when it is inhabited, and an empty unrelated factor would make $\Gamma \vdash \varphi$ vacuous. Across factors, quantifiers commute. `absurd` is the one claim judged on the whole of $\Gamma$, which is empty when any factor is.

**Games.** The game of 1.3 is Hintikka's game semantics: `fix` is the falsifier's move, an open variable the verifier's, and a proposition holds when the verifier has a winning strategy. A strategy for y is a Skolem function of the variables introduced before y, and a proof constructs one. With atoms of type `Prop`, this is the game that defines quantified Boolean formulas.

**Propositions as types.** A proposition is a type in `Prop` and a proof is an element of it, so `P by p` is $\Gamma \vdash p : P$, and `def name : P by { … }` is `x : T := t` with T a proposition. A theorem is a dependent function from its closed variables and their conditions to its conclusion, and `with t for x` applies it. Proofs are irrelevant to meaning, which is why a named proof may be cited before it is written.

| Telescope | Theory | Lean |
| --- | --- | --- |
| `let x : T` | Judgement $\Gamma \vdash x : T$ | `(x : T)` |
| A condition on an open x | Refinement type $\{x : A \mid P\,x\}$ | Hypothesis `(h : P x)` |
| `fix x`, then $\varphi$ | $\Pi$, right adjoint of weakening; $\forall$-introduction | `∀ x, P x → φ`; `intro x hx` |
| `exists x`, `unique x` | Truncated $\Sigma$, left adjoint; $\exists!$ | `∃ x, …`, `∃! x, …` |
| `x := t` | A let-binding, a constant | `set x := t with hx` |
| `let fix x where P; exists x by h` | $\exists$-elimination | `obtain ⟨x, hx⟩ := h` |
| `with t for x` | $\forall$-elimination | `h t` |
| `if K then { … }` | $\Rightarrow$-introduction | `intro hK` |
| `case P then { … }` | $\lor$-elimination | `rcases`, `by_cases` |
| `if not P then { …; absurd }` | Classical reductio | `by_contra` |
| `def` without `return` | Predicate, $\lambda$-abstraction | `def Name … : Prop := …` |
| `def` with `return y` | Definite description, from at most one y | `def f … : T := …` |
| `def name : P by { … }` | An element of P | `theorem name : P := by …` |
| `Set[x : A where C](x)` | Comprehension | `{x : A ∣ C}` |
| `use t for x` | $\exists$-introduction for the goal's variable | `use t`, `refine ⟨t, ?_⟩` |
| `absurd by P, not P` | $\bot$, from a fact and its negation | `absurd h hn` |

**Translation** is line by line and deterministic once the block is written: line order fixes the quantifiers, derived forms are expanded first, and Lean's kernel checks the result. Each partial operation emits an obligation, and the translator must not rely on Lean's total versions, in which $1/0 = 0$, or a statement can become silently false. `x := t` is a closed variable with one arrow and compiles to `set x := t with hx`, so $x = t$ is a fact. An LLM may help in either direction without changing the meaning.

**Background.** Telescopes come from de Bruijn (1991) and Martin-Löf type theory (1984), quantifiers as adjoints from Lawvere (1969), game semantics from Hintikka (1973), and refinement types from work such as Liquid Haskell (2014). Mizar, Isabelle/Isar and Naproche are earlier readable formal languages; Telescope stays closer to a small programming language than to prose, so its order of statements is never ambiguous.

## 12. Building a full system

0.3.0 fixes what propositions mean and how they are proved. A full system must also decide the following; where a likely answer is known, it is given.

1. **Grammar and reading rules.** A formal grammar, the rules of sections 1 and 2 made exact for nested blocks and bound variables, and the dependency analysis that splits $\Gamma$ into factors.
2. **Types.** Inference, the upward casts of section 4, sets as domains (compiled to subtypes), and the rejection of undetermined types.
3. **Definedness.** Each partial operation, such as `/`, `-` on N, `sqrt`, `card` (which needs `Finite`), `inf` and `sup` in R (which need a nonempty, bounded set; in ENat or ENNReal they need nothing), integrals and limits, emits an obligation.
4. **Definitions.** Recursive definitions and user inductive types, which 0.3.0 omits, so Sauer's lemma stays `by ?`. Until then inductive types are imported from Lean by name, and `induction` covers N and Finset.
5. **Translation details.** Index shifts between `a...b` and `Fin n`, casts between types that look alike but differ in Lean, and the round trip from Lean back to Telescope.
6. **Filters.** `fix n eventually`, `fix w almost(P)` and `exists n frequently`, compiled to mathlib's filters, would shorten every limit and give probability its "almost surely".
7. **Structures.** Bundled structures (`let fix G : Group`), bridges to type classes, and user infix relations such as `x <= y` for an order. Until then algebra is written unbundled, as in section 5, and set operations by mathlib's names.
8. **Obvious steps.** How much automation a statement with no reason may use, and how a failed step is reported.
9. **Translator.** A small translator for sections 1 and 6 to 8 on N and R, so that the examples are compiled rather than checked by hand. Not part of 0.3.0.

## 13. Glossary

| Term | Meaning |
| --- | --- |
| Arrow | A pairing of a variable with one value it may take |
| Open, closed | A variable is open until `fix` closes it; then its arrows cannot change |
| Condition | A statement about an open variable; it narrows that variable's arrows and never fails |
| Assertion | A statement about closed variables only; it must hold along every arrow |
| Claim | An assertion, or `exists`, `not exists` or `unique` about what is left |
| Linked group | Variables joined by a statement that mentions them together, or by a dependent type; each group is judged apart (a factor of $\Gamma$) |
| The game | Closed variables are the opponent's moves, open ones ours, each made where introduced and seeing only earlier moves |
| Block | Statements in braces forming one proposition: a function from its context to a proposition |
| Statement | One line of code, as in a program; a semicolon separates statements written on one line |
| Witness | Our move for an open variable in a proof, `use t for x` |
| Goal, fact | In a proof, what is to be shown, and what is known |
| Obligation | A fact a statement needs in order to be defined, such as $t \ge 0$ for `sqrt(t)` |
| Absurd | The claim that the whole context has no arrows left; it closes any goal |

| Written | Means |
| --- | --- |
| `let x : T`, `let x in S` | Introduce x with type T, or in the set S |
| `S where C`, `;`, `,` | Separate statements |
| `fix x`, `let fix x : T` | Close x ($\forall$) |
| `exists x`, `not exists x`, `unique x` | $\exists$, $\neg\exists$, $\exists!$ over what is left, for each value of what is closed above |
| `{ … }` | A block, itself a proposition |
| `def P(…) { … }` | A named proposition |
| `def f(…) -> T { …; return t }` | A function giving a value; `return y` owes at most one y |
| `x := t`, `if c then a else b` | A constant (section 3), and a conditional term |
| `B[x in S where C](t)` | Aggregate B over a fresh x |
| `not`, `and`, `or`, `if … then`, `iff` | Connectives, tightest first |
| `P by p` | p proves P |
| `let fix x where P; exists x by h` | Take any such x; there is one, by h |
| `with t for x` | Use a block fact at t |
| `case P then { … }` | One branch of a covering case split |
| `by induction n`, `by library`, `by lean { tac }`, `by ?` | Reason words |
| `def name : P by { … }` | A named proof of P |
| `# pseudo telescope` | A draft, never compiled |
| `use t for x` | Give the witness for the goal's open x |
| `absurd`, `absurd by P, not P` | No arrow is left: closes any goal |
| `by unfold D` | Unfold the definition D |
