*Telescope 0.4.1*

## Introduction

Telescope is a way of writing mathematics so that nothing about its structure is left for the reader to guess: which variables are fixed, what depends on what, and which lines are assumptions and which are claims. It is meant for daily work. Use it to write a cleaner version of your own argument, or to rewrite a textbook proof until you are sure what it says.

Telescope borrows from programming, where context is managed with scope, functions and the order of statements, and from logic, where the order of quantifiers carries the meaning. A Telescope text still reads as mathematics. Inside a statement you may write any mathematics a colleague would read without ambiguity, such as `f is continuous on [a, b]`. Telescope only fixes the structure around it.

Telescope is being designed, not implemented. Nothing runs or checks it yet, so this document describes what a text means rather than how a machine would process it, and it is free to try out new ways of writing.

The reader is assumed to know some programming, classical logic, a little type theory and undergraduate mathematics.

- **Part I. Core** builds the whole language from a handful of keywords and one picture, the variable tree.
- **Part II. Additional features** adds the shorthand you will actually type: `let fix`, `where`, `def` and friends.
- **Part III. Proof writing** shows how to prove what Part I lets you state.
- **Part IV. Theoretical background** makes the picture precise and connects it to logic, type theory and Lean.

## Part I. Core

Part I uses only `let`, `fix`, statements separated by lines or `;`, `exists`, `not exists`, `unique`, blocks `{ ... }`, `lambda`, and the usual connectives `not`, `and`, `or`, `if ... then` and `iff`. Everything else in the language is shorthand for these.

### 1. Variables and the variable tree

A **variable** is a name that can represent objects of some type. `let` introduces one:

```
let x : R
```

Picture x with an arrow to every real number it could stand for: `x -> 0`, `x -> 1.5`, `x -> sqrt(2)`, and so on. Each such arrow is a **representation arrow**, and choosing one is an **application** of x.

A second variable adds a second level. Under every application of x hang all the applications of y:

```
let x : N
let y : N
```

```
root
  x -> 0
    y -> 0, y -> 1, y -> 2, ...
  x -> 1
    y -> 0, y -> 1, y -> 2, ...
  ...
```

This is the **variable tree**. It has one level per variable, in the order of the `let`s. Its nodes are applications, and an edge from `x -> 1` down to `y -> 2` is a dependency: y is chosen after x, so the choice of y may depend on x. The root is not an application. A path from the root to the bottom picks one value for every variable.

A type is a type in the type-theoretic sense. You can read it as the collection a variable ranges over, and Part I needs nothing more.

### 2. Context statements trim the tree

Every line is a **statement**. Statements come in two **kinds**:

- A **judgement** gives a variable its type, such as `x : R`.
- A **proposition** is true or false of its variables, such as `x^2 = 2`.

They also play one of two **roles**: a **context statement** defines what a variable may be, and a **claim statement** must hold. Section 4 says which role a statement takes. Until something is fixed, every judgement and proposition is a context statement.

A context statement removes the applications where it is false:

```
let x : R
x^2 = 2 # only x -> √2 and x -> −√2 are left
```

The statements that shape a variable form its **context**. Here the context of x is `x : R` and `x^2 = 2`, and it leaves two applications.

A context statement can mention several variables. It then removes whole paths, and a node that loses every path below it goes too:

```
let x : N
let y : N
y < x # under x -> 0 nothing is left, so x -> 0 is removed as well
```

A context statement never fails. At worst it leaves nothing, and that is still a valid context.

### 3. Asking what is left: `exists`, `not exists`, `unique`

Context statements only trim. To say something, ask what is left:

```
let x : R
x^2 = 2
exists x # true: x -> √2 is left
```

```
let x : Q
x^2 = 2
not exists x # true: no rational application is left, so √2 is irrational
```

```
let x : R
x^3 = 8
unique x # true: only x -> 2 is left
```

`exists x`, `not exists x` and `unique x` are claim statements: they must be true, and the text is wrong if they are not. They count applications of x that survived every context statement so far. One line may count several variables at once, as in `exists x, y`.

The same lines can be written with `;`, which separates statements on one line: `let x : R; x^2 = 2; exists x`.

### 4. Fixing and claim statements

`fix x` **freezes** x's level. From then on nothing may remove an application of x, and x reads as "for every x that is left".

After a fix, a statement that mentions only fixed variables is a **claim statement**. It has to hold for every application, and if it is false for one, the whole text is false:

```
let p : N
Prime(p)
fix p # p is now every prime
p mod 2 = 1 # false: it fails at p -> 2
```

The repair is to trim before fixing. `p != 2` written above `fix p` is a context statement, so it removes `p -> 2` instead of failing on it:

```
let p : N
Prime(p)
p != 2
fix p
p mod 2 = 1 # true: ∀p. Prime(p) ∧ p ≠ 2 → p is odd
```

That is the whole rule of roles:

- **Before** a variable is fixed, a statement about it is a context statement. It trims.
- **After** every variable a statement mentions is fixed, it is a claim statement. It must hold.

Fixing claims nothing about existence. If no application of p were left, every claim about p would hold trivially. To claim that some are left, use `exists p` before the fix.

A judgement can be a claim too. If x was declared real and its context leaves only 0 and 1, then after `fix x` the line `x : N` claims that every remaining x is a natural number.

### 5. Order is meaning

A statement that mentions a fixed variable and an unfixed one is a context statement on the unfixed one, applied separately under each fixed application. `exists` then asks whether every fixed application still has something below it. Here is Euclid's theorem:

```
let n : N
fix n
let p : N
p > n; Prime(p) # under each n -> a, keep the primes above a
exists p # true: every n still has a p below it
```

The tree reads $\forall n\ \exists p.\ p > n \land \mathrm{Prime}(p)$. Now swap the order of the `let`s:

```
let p : N
Prime(p)
let n : N
fix n
p > n
exists p # false: no prime exceeds every n
```

Now p is chosen first and n hangs below it, frozen. `p > n` mentions p, which is unfixed, so it trims p. It fails at some `n -> a` under every `p -> b`, and since n is frozen that failure cannot be absorbed at n. It climbs to `p -> b` and removes it. Nothing is left, and `exists p` fails. The text says $\exists p\ \forall n.\ p > n$, which is false.

The general picture: a failure climbs up through frozen levels and stops at the first unfixed application, which it removes. If it reaches the root, a claim is false. This refines the rule of section 4: a statement whose variables are all fixed is a claim only when no unfixed level sits above them. Otherwise its failure stops at that level and trims it. Frozen levels behave like $\forall$ and unfixed ones like $\exists$, in the order of the `let`s.

**When you trim matters.** Take S = {1, 2, 3}:

```
let x : S; let y : S
y > x # x -> 3 has no y left, so it is removed: x -> 1: y -> 2, y -> 3 | x -> 2: y -> 3
fix x # x is every value in {1, 2}
y < 3 # removes y -> 3: x -> 1: y -> 2 | x -> 2: nothing left
exists y # false at x -> 2
```

The empty branch under `x -> 2` is allowed. Only `exists y` complains about it. Had `y < 3` come before `fix x`, it would have removed `x -> 2` as well, and the same `exists y` would be true for the single remaining x. Trimming before a fix shrinks what you claim about; trimming after it becomes something you must prove.

**Counting under a fix.** Fermat's theorem on sums of two squares counts applications under each fixed p:

```
let p : N
Prime(p); p mod 4 = 1
fix p
let a : N; let b : N
a <= b; p = a^2 + b^2
unique a, b # for every such p, exactly one pair is left
```

`a <= b` removes the swapped pair, so `unique` is about the representation, not its order.

### 6. Separate trees

Variables share a tree only when some statement mentions them together. Until then each has its own tree with its own root, and a statement is judged in the tree of the variables it mentions:

```
let y : N
y < 0 # y's tree is now empty
let x : N
fix x
x >= 0 # true: x is judged in its own tree, where y plays no part
```

If x and y shared a tree, the empty y would have removed everything, and every claim about x would hold trivially. Keeping them apart stops an unrelated empty variable from making claims vacuous.

A statement that mentions variables from two trees joins them into one, with levels in the order of the `let`s. Independent claims stay independent:

```
let x : N; let y : N
fix x; x >= 0 # claim about x alone
fix y; y >= 0 # claim about y alone
```

### 7. Blocks and scope

Braces make a **block**: a group of statements that together form one proposition. A block sees every variable declared above it, and the variables it declares live only inside it. On leaving the block, its own levels are removed from the tree, and what they did to the outer variables stays.

The $\varepsilon$-$\delta$ limit of f at a is a block inside a larger text:

```
let f : R -> R; let a : R; let L : R
fix f; fix a; fix L
let e : R
e > 0; fix e
let d : R
d > 0
{
  let x : R
  0 < |x - a| < d
  fix x
  |f(x) - L| < e
}
exists d
```

Read it level by level. e is fixed, so it is every positive real. d is unfixed and may depend on e. The block is a proposition about e and d, judged at each `d -> s`. Inside it, x is fixed, so it is every x within s of a, and `|f(x) - L| < e` must hold for each of them. If it fails at some x, the block is false at `d -> s`, and since d is unfixed, the block removes `d -> s`. So the block keeps exactly the d that work for every x. On leaving, the x level is removed, and `exists d` asks whether every e still has a d:

$$
\forall e > 0\ \exists d > 0\ \forall x\ \bigl(0 < |x - a| < d \to |f(x) - L| < e\bigr)
$$

Moving one line changes the proposition, as moving words would in a textbook. Continuity at every point puts x above d, so d may depend on x:

```
let f : R -> R; fix f
let x : R; fix x
let e : R; e > 0; fix e
let d : R; d > 0
{ let y : R; |x - y| < d; fix y; |f(x) - f(y)| < e }
exists d
```

Uniform continuity moves x into the block, below d, so one d must serve every x:

```
let f : R -> R; fix f
let e : R; e > 0; fix e
let d : R; d > 0
{ let x : R; let y : R; |x - y| < d; fix x; fix y; |f(x) - f(y)| < e }
exists d
```

**What a block says.** A block is a proposition about the variables above it. At each application of those variables, run the block's lines with that application as the block's own root. The block is **true** there if no failure reaches that root, and **false** there if one does. A failure inside a block stops at its boundary. Outside, the block then acts like any other statement: where it is false, it trims an unfixed variable or fails a claim.

So inside a block the outer variables are given, and an `exists` inside fails the block's root, not the outer tree. Take S = {1, 2, 3}:

```
let x : S
{ let y : S; y > x; exists y } # true at x -> 1 and x -> 2, false at x -> 3, so it removes x -> 3
```

Because a block has a truth value at each application, `not`, `and`, `or` and `iff` combine blocks the way they combine any propositions:

```
let x : S
not { let y : S; y > x; exists y } # true only at x -> 3, so only x -> 3 is left
fix x
x = 3 # true: x is the largest element
```

**Close every variable.** A variable declared in a block and still unfixed at its end must be closed by `exists`, `not exists`, `unique` or `return` (section 13). Otherwise the text is invalid:

```
let fix x : S
{ let y : S; y > x } # invalid: y is never closed
```

Without this rule the block would be true everywhere, since trimming y never reaches the block's root, and a forgotten `exists` would quietly make a definition say nothing.

### 8. Lambda

The limit above is about one f, a and L. To state it for any, give the block parameters. A **lambda** is a block whose fixed outer variables are passed in:

```
lambda (f : R -> R, a : R, L : R) {
  let e : R; e > 0; fix e
  let d : R; d > 0
  { let x : R; 0 < |x - a| < d; fix x; |f(x) - L| < e }
  exists d
}
```

Parameters behave like fixed variables of the body, and applying the lambda substitutes the arguments for them. A plain block is a lambda with no parameters, applied at once: `{ S }` means `(lambda () { S })()`. Its context is whatever surrounds it, which is why a block sees the variables above it.

A lambda whose body is a proposition is a predicate. A lambda can also be named with nothing new: a name is a variable whose context leaves exactly one application.

```
let Limit : (R -> R) -> R -> R -> Prop
Limit = lambda (f : R -> R, a : R, L : R) { ... }
fix Limit # one application is left: Limit is a constant
let g : R -> R; g = lambda (t : R) { return t^2 }; fix g
Limit(g, 0, 0) # true
```

A function of several arguments is curried: `(R -> R) -> R -> R -> Prop` takes f, then a, then L, and `Limit(g, 0, 0)` is short for `Limit(g)(0)(0)`.

Part II writes the same thing as `def Limit(f : R -> R, a : R, L : R) { ... }`.

### 9. One statement at a time, and common mistakes

Statements are judged one at a time, in order. `A; B` and a top-level `A and B` are the same: statement A, then statement B. This keeps a claim from hiding inside a context statement. With x fixed and y unfixed:

```
let x : N; fix x
let y : Z
x < 2; y >= 0 # a claim about x, then a context statement on y
```

```
let x : N; fix x
let y : Z
not (x >= 2 or y < 0) # one statement, which mentions y: a context statement
```

Logic calls the two lines equal, but they mean different things. The second never fails. At `x -> 5` it simply removes every y.

The tree also explains the mistakes that are easiest to make.

**A fix in the wrong place.** Here `exists y` was meant to be a claim for every x, but x is not fixed yet:

```
let x : N; let y : N
y < x
exists y # nothing above y is fixed: this removes x -> 0 and claims only that some x has a y
fix x
x > 0 # true, but only because exists y quietly removed x -> 0
```

With nothing fixed above it, `exists y` trims the unfixed variables above y, so it acts as an assumption on them. Fix first when you mean "for every x".

**A variable never asked about.** At the top level, a context statement on y that is never followed by `exists y`, `not exists y` or `unique y` claims nothing. The lines are valid but say nothing about y. Inside a block the same lines are invalid (section 7).

**The wrong order of `let`s.** $\forall\exists$ and $\exists\forall$ differ only in order, as Euclid showed in section 5. Read your `let`s top to bottom and say "for every" at each fixed variable and "there is" at each unfixed one that gets an `exists`. If that sentence is not the one you meant, move a line.

## Part II. Additional features

Every feature in Part II is shorthand for Part I, or a convenience on top of it. Each section says what it expands to.

### 10. `let fix`, `where` and `,`

Three shorthands cover most of the typing in Part I:

| Write | Means |
| --- | --- |
| `let x, y : T` | `let x : T; let y : T` |
| `let x : T where C` | `let x : T; C` |
| `let fix x : T` | `let x : T; fix x` |
| `let fix x : T where C` | `let x : T; C; fix x` |
| `A, B` after `where` | `A; B` |
| `let x in S` | `let x : A; x in S`, with A the type of S's elements |
| `let fix x in S where C` | `let x : A; x in S; C; fix x` |

Several variables share one `where`: `let fix x, y : T where C` means `let x : T; let y : T; C; fix x; fix y`, so C comes after both declarations and may mention either.

In `let fix x : T where C`, the `where` part comes **before** the fix. That is what you almost always want: C says which x you are talking about. Fixing first would turn C into a claim about every x in T.

A line that ends in `where` or `,` continues on the next, so a long list of context statements takes one indented line each. The odd primes and the limit from Part I become:

```
let fix p : N where Prime(p), p != 2
p mod 2 = 1
```

```
let fix f : R -> R
let fix a, L : R
let fix e : R where e > 0
let d : R where d > 0
{ let fix x : R where 0 < |x - a| < d; |f(x) - L| < e }
exists d
```

### 11. `indep`

Sometimes the natural place to declare a variable is after one it must not depend on. `indep` says so:

```
let fix s : N -> R
let fix n : N
let M : R indep n
|s(n)| <= M
exists M # one M for every n: s is bounded
```

`let M : R indep n` declares M here but puts its level above n's, as if it had been declared before n. The text reads $\forall s\ \exists M\ \forall n.\ |s(n)| \le M$. Without `indep` it would read $\forall s\ \forall n\ \exists M$, which is true of every sequence.

`indep` may name several variables, `let y : T indep x, z`, and comes before `where`: `let M : R indep n where M > 0`. A variable declared with `indep` may still depend on the variables it does not name.

`indep` is allowed only when it amounts to reordering the `let`s, so some order of declarations must give every variable exactly the dependencies you wrote. This rules out the following, where y may see only x and w only z. No order of `let`s gives that, so the text is invalid:

```
let x; let z
let y indep z
let w indep x, y
```

Part IV explains why: this is a branching quantifier, and it would take Telescope beyond first-order logic.

### 12. Naming: `let :=` and `def`

Section 8 named a lambda by giving a variable exactly one application. `let x := t` does that in one line:

| Write | Means |
| --- | --- |
| `let x := t` | `let x where x = t; fix x` |
| `let x : T := t` | `let x : T where x = t; fix x` |
| `def Name(params) { body }` | `let Name := lambda (params) { body }` |
| `def Name { body }` | `let Name := lambda () { body }`, used without parentheses |
| `let a(x : A) := t` | `def a(x : A) { return t }` |
| `let a(x : A) : T := t` | `def a(x : A) -> T { return t }` |

A name is a fixed variable with one application, so it is a constant, and a wrong claim about it is false like any other. `let x := t` starts with `let` like every other declaration, so a bare `x := t` never introduces a name. A `def` captures the context around it, just as a block does.

**Sequences.** The last two rows name a function by its formula, as in "let $a_n = n^2 + 1$". Write the parameter's type in the parentheses, so the reader knows what n ranges over. In a statement, `a_n` means `a(n)`, and a longer index takes parentheses, as in `a_(n + 1)`. So an underscore is never part of a name.

```
let a(n : N) : R := 1 / (n + 1)
let fix n : N
a_(n + 1) < a_n # the same as a(n + 1) < a(n)
```

A `def` without `return` is a predicate:

```
def Prime(p : N) {
  p > 1
  { let fix d : N where divides(d, p); d = 1 or d = p }
}
```

`Prime(1)` is false, because the first line fails. The limit of section 7 becomes:

```
def Limit(f : R -> R, a : R, L : R) {
  let fix e : R where e > 0
  let d : R where d > 0
  { let fix x : R where 0 < |x - a| < d; |f(x) - L| < e }
  exists d
}
```

A block is a proposition, so it may appear anywhere a proposition can: after `where`, or under `not`, `and`, `or`, `if ... then ...` and `iff`. Section 7 says what its value is at each application.

### 13. Functions that return values

A block with `return` gives a value instead of a proposition:

```
def sqrt(x : R) -> R {
  let y : R where y >= 0, y^2 = x
  return y
}
```

In tree terms, `return y` hands back the application of y that is left. So the body owes **at most one** y for each application of the parameters. For $x \ge 0$ exactly one is left. For $x < 0$ none is, so `sqrt(t)` is undefined there, and every use of it carries the obligation $t \ge 0$. `1/x` needing `x != 0` is the same rule.

When a text uses a partial function, put the obligation in the context above it, where a reader will see it:

```
let fix t : R where t >= 0
sqrt(t)^2 = t
```

A block without `return` owes nothing for its own result, but the uses inside it still carry their obligations.

**Facts before `return`.** A value body may contain claim lines before `return`. Each becomes a fact for the lines below it, so an obligation that does not follow from the context can cite its reason there:

```
def inv<A : Type, B : Type>(f : A -> B where Injective(f), Surjective(f)) -> (B -> A) {
  Bijective(f) by f # injective and surjective
  return inverse(f) # inverse owes Bijective(f), the line above
}
```

**An unmet obligation makes a text invalid.** Each obligation must follow from the lines above the use, context statements included. If it does not, the text is not false but invalid (section 26): it says nothing at all.

```
let x : R
sqrt(x) > 1 # invalid: nothing above says x >= 0
```

```
let x : R where x >= 0, sqrt(x) > 1 # valid: x >= 0 comes first
```

**Conditions on parameters.** A parameter may carry `where`. The condition is known inside the body, and each use owes it:

```
def mean(s : N -> R, n : N where n >= 1) -> R {
  return sum[i in 1...n](s(i)) / n # n != 0, since n >= 1
}
```

`mean(s, 0)` is invalid, and `mean(s, k)` needs $k \ge 1$ from the lines above it.

**Standard functions** carry their usual conditions: `log(x)` owes x > 0, `sup[x in S](x)` owes S nonempty and bounded above, `max` a nonempty finite collection, and `card(S)` as a natural number a finite S.

### 14. Implicit parameters

Parameters in angle brackets are the ones the other parameters depend on, usually types. They are filled in from the arguments where the function is used:

```
def Surjective<A : Type, B : Type>(f : A -> B) {
  let fix b : B
  let a : A where f(a) = b
  exists a
}
```

`Surjective(f)` reads A and B off the type of f.

### 15. Aggregates, types and numbers

Some functions use all of a variable's values at once. Square brackets open a fresh context for them:

```
sum[i in 1...n](i^2) # 1² + 2² + … + n²
Set[x : R where x^2 < 2](x) # the set of x with x² < 2
Set[a in A](f(a)) # the image of A under f
card(Set[s : Perm(Fin(n)) where Derangement(s)](s))
```

`B[x in S where C](t)` builds the tree of `let x in S; C`, collects the value of t at every application left, and applies B to the collection: a multiset for `sum` and `prod`, a set for `Set`. The variable is bound. It lives only inside the brackets and is not a level of the outer tree, so with n fixed, `2 * sum[i in 1...n](i) = n * (n + 1)` is a claim about n alone. `a...b` is the integers from a to b.

**Probability** uses the same brackets, with a measure in place of the collection. `P[w ~ D](phi)` is the probability that $\varphi$ holds when w is drawn from D, and `E[w ~ D](t)` is the expected value of t. As in any aggregate, w is bound inside the brackets. A sample of m independent draws is `S ~ D^m`:

```
P[w ~ D](X(w) >= t) # the probability that X is at least t
E[w ~ D](X(w)) # the expectation of X
P[S ~ D^m](S(0) = S(1)) # two of the m draws agree
```

Plain `E[X]` and `P(X >= t)` hide which variable is drawn, so Telescope does not use them.

**Sets as types.** A set of elements of A is a predicate on A, and `x in S` means `S(x)`. A set used as a type means its elements, so `let x : S` is the same as `let x in S`, and `C -> Bool` with C a set is a function on the elements of C. A structure used as a type means its carrier: for a group G, `let fix g : G` takes every element of G.

**Bool and Prop are different types.** Prop is the type of propositions, such as `x > 0` or a block. Bool is data with two values, true and false, as in a sequence of bits `N -> Bool`. A proposition becomes a Bool only where a type asks for one: a function declared to give Bool casts the proposition it returns, to true where it holds and false where it does not. A lambda names its value type after its parameters, as a `def` does:

```
let fix s : N -> R
let pos := lambda (n : N) -> Bool { return s(n) > 0 } # a sequence of bits
let fix n : N where pos(n) = true # a Bool is compared, not asserted
```

**Numbers.** Write numbers as a mathematician would. $\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}$, and each operation is read in the smallest of these types that holds its operands and in which the operation is defined. So with z : C, `|z| < 1` compares two reals, and `n / 2` with n : N is read in Q. The tower also includes the standard completions, such as $\mathbb{N} \cup \{\infty\}$ and the extended reals, so comparing a value in $\mathbb{N} \cup \{\infty\}$ with a real is read in the extended reals. Where a reader could take a type two ways, write it, as in `(card(S) : Q) / card(W)`.

**Names.** A name not defined in the text, such as `Perm`, `gcd` or `Continuous`, means what it means in standard mathematics. A declared variable hides a standard name with the same spelling: after `let fix P : N -> Prop`, P(3) applies that predicate, not a probability. A document may fix its own notation for names its field uses differently, in a notation paragraph at the top. That notation holds for the whole document.

**Structures from parts.** To say that some parts form a structure, state a predicate on the parts, as with `IsProbabilityMeasure(D)`. For example, `IsFunctor(Fob, Fmor)` says that a map on objects and a map on morphisms form a functor. Such a predicate means what it means in standard mathematics, or is defined in the text.

**Symbols.** Code is plain ASCII. A symbol is written as its LaTeX name without the backslash: `circ`, `times`, `cup`, `infty` and `emptyset`, and in the same way for any other symbol, such as `cap` or `subseteq`. Comparisons and arrows keep their ASCII forms: `<=`, `>=`, `!=` and `->`. Math in prose, between dollar signs, keeps its usual symbols.

```
let fix z : R times R # a pair
let fix S, T : Set(N)
card(S cup T) <= card(S) + card(T)
let fix k : N cup {infty} where k != infty # a finite value of N cup {infty}
```

**Composition** is `g circ f`, "first f, then g", so `(g circ f)(x)` is `g(f(x))`. A source that writes the diagrammatic $f ; g$ must be reversed when transcribed, because `;` separates statements and never composes.

**Dependent functions.** `(x : A) -> B(x)` is the type of functions whose value at x lies in B(x), the $\Pi$ type of section 27. A lambda or `def` may name a value type that mentions its parameters:

```
# for each n, the vector (0, 1, ..., n - 1) in R^n
let v : (n : N) -> R^n := lambda (n : N) -> R^n { return lambda (i : Fin(n)) -> R { return i } }
```

When B does not depend on x, `(x : A) -> B` is the plain `A -> B`.

**Tuples.** `A^n` is `Fin(n) -> A`, a tuple indexed from $0$ to $n - 1$, so `p : V^(k + 1)` has entries $p(0)$ to $p(k)$. A pair `z : A times B` has components z.1 and z.2. Where `R^n` is meant as a vector space, it is the same set with its usual structure.

### 16. Drafting first

The order of `let`s is the hard part of a statement, and the details are not. So settle the order first in a draft marked `# pseudo telescope`, where anything goes inside a line:

```
# pseudo telescope
let fix f where f is continuous on [a, b]
let M where |f(x)| <= M for all x in [a, b]
exists M
```

Then make each line precise. The draft already says $\forall f\ \exists M$, and making it precise only spells out "for all x" as a block:

```
def Bounded(f : R -> R, a : R, b : R) {
  let M : R
  { let fix x : R where a <= x <= b; |f(x)| <= M }
  exists M
}
let fix a, b : R where a <= b
let fix f : R -> R where f is continuous on [a, b]
Bounded(f, a, b)
```

The last text still has an informal line, `f is continuous on [a, b]`. That is fine: it is unambiguous, it binds no variable of its own, and nothing about the structure depends on how it is spelled. Informal content that binds a variable, such as `|f(x)| <= M for all x in [a, b]` in the draft, becomes a block, a lambda or an aggregate in the finished text, as it did above.

### 17. Gallery

Each example is its own text, with the definitions above in scope. Read the `let`s top to bottom and say "for every" at each fixed variable and "there is" at each one that gets an `exists`.

**Cantor.** No map from A onto its power set, and every sequence of reals misses a real:

```
let fix A : Type
let f : A -> Set(A) where Surjective(f)
not exists f
```

```
let fix s : N -> R
let x : R where { let fix n : N; s(n) != x }
exists x
```

**Goldbach's conjecture**, which nobody has proved, is as easy to state:

```
let fix n : N where n >= 2
let p, q : N where Prime(p), Prime(q), p + q = 2 * n
exists p, q
```

**Bolzano–Weierstrass.** `exists phi, L` asks for a subsequence and its limit together:

```
let fix s : N -> R where s is bounded
let phi : N -> N where phi is strictly increasing
let L : R where s circ phi tends to L
exists phi, L
```

**Zorn's lemma.** A hypothesis that is itself a $\forall\exists$ statement is a block after `where`:

```
let fix X : Type
let fix le : X -> X -> Prop where
  le is a partial order,
  {
    let fix C : Set(X) where C is a chain
    let u : X where { let fix c in C; le(c, u) }
    exists u
  }
let m : X where { let fix y : X where le(m, y); y = m }
exists m
```

**The mean value theorem:**

```
let fix a, b : R where a < b
let fix f : R -> R where
  f is continuous on [a, b],
  f is differentiable on (a, b)
let c : R where a < c < b, f'(c) = (f(b) - f(a)) / (b - a)
exists c
```

**A graph is connected** when any two vertices are joined by a path. The path is declared after its endpoints, so it may depend on them:

```
def Connected<V : Type>(E : V -> V -> Prop) {
  let fix u, w : V
  let k : N
  let p : V^(k + 1) where
    p(0) = u, p(k) = w,
    { let fix i : N where i < k; E(p(i), p(i + 1)) }
  exists k, p
}
```

**Markov's inequality**, with probability written as in section 15:

```
let fix W : Type
let fix D : Measure(W) where D is a probability measure
let fix X : W -> R where
  X is integrable over D,
  { let fix w : W; X(w) >= 0 }
let fix t : R where t > 0
P[w ~ D](X(w) >= t) <= E[w ~ D](X(w)) / t
```

**Knights and knaves.** In classical logic a variable of type `Prop` has two applications, a true proposition and a false one. Knights always tell the truth and knaves always lie. A says "B is a knave", and B says "we are the same kind":

```
let A, B : Prop # A: "A is a knight"
A iff not B # what A says holds exactly when A is a knight
B iff (A iff B)
unique A, B # the island has exactly one reading
fix A, B
A and not B # A is the knight
```

Context statements are the premises, so `exists A, B` says they are consistent, and fixing then claiming is an entailment.

## Part III. Proof writing

A proof is a strategy in the tree. Where the claim says "for every x", the proof takes an arbitrary x. Where it says "there is a y", the proof picks one. Part III gives a handful of keywords for these moves; everything else is Part I.

### 18. A first proof

`P by { ... }` says that the block proves P. The block sees everything above it. Here is the odd prime of section 4:

```
let fix p : N where Prime(p), p != 2
p mod 2 = 1 by {
  if p mod 2 != 1 then {
    divides(2, p) # p mod 2 = 0
    2 = 1 or 2 = p by Prime(p) with 2 for d
    absurd # neither: 2 != 1, and p != 2
  }
}
```

Three rules read it:

- **Every line is a fact.** It must follow from the lines above it, context statements included.
- **A line with no reason must follow in one obvious step.** A step that needs more says why with `by`, here citing `Prime(p)` at d = 2.
- **A line that starts with a relation continues the chain above it**, as in `a = b` then `= c`. The chain proves its first term against its last. A chain of `iff` means every item is equivalent to every other.

Outside a proof, a claim with no `by` is stated without proof, as in Parts I and II. Inside one, it is checked.

### 19. Proofs follow the goal

The goal is the proposition before `by`. Its shape says what to write next, and each step changes the goal:

| The goal says | The proof writes | In the tree | Textbook |
| --- | --- | --- | --- |
| `fix x`, or a block `{ let fix x ...; phi }` | `fix x` | Take an arbitrary frozen application; its context statements become facts | "Let x be arbitrary" |
| `exists x` | `use t for x` | Keep the application `x -> t`; x's context statements at t become things to prove | "Take x = t" |
| `not exists x` | `fix x`, then reach `absurd` | Show every application of x is removed | "Suppose there were one" |
| `unique x` | `use t for x`, then fix any other and show it equals t | Exactly one application is left | "It exists, and any two agree" |
| `if A then B` | `if A then { ...; B }` | Trim to the part of the tree where A holds | "Assume A" |
| `A iff B` | `if A then { ... }` and `if B then { ... }` | Both trims | "Both directions" |
| anything | `case P then { ... }`, `case Q then { ... }` | Split the tree; the cases must cover it | "In the first case" |
| anything | `if not G then { ...; absurd }` | Show the part where G fails is empty | "Suppose not" |

`absurd` says the tree has no applications left, so it proves any goal. It is shown by citing a fact and its negation, `absurd by P, not P`, or written bare when that is obvious.

**Cantor's theorem.** The goal is `not exists f`, so the proof takes any surjective f and reaches `absurd`:

```
let fix A : Type
let f : A -> Set(A) where Surjective(f)
not exists f by {
  fix f # Surjective(f) is now a fact
  let D := Set[a : A where not (a in f(a))](a) # the diagonal set
  let fix d : A where f(d) = D; exists d by Surjective(f) with D for b
  d in D iff not (d in f(d)) by D
    iff not (d in D) by d
  absurd # d in D iff not (d in D)
}
```

The line `let fix d : A where f(d) = D; exists d by ...` takes any d with f(d) = D and shows there is one. That `exists` is what lets facts about d serve a goal that does not mention d.

**The diagonal argument.** The goal is `exists x`, so the proof gives x and checks it:

```
let fix s : N -> (N -> Bool)
let x : N -> Bool where { let fix n : N; s(n) != x }
exists x by {
  use lambda (n : N) -> Bool { return s(n)(n) = false } for x
  fix n # the goal is now s(n) != x
  s(n)(n) != x(n) by x
}
```

**After `use`.** `use t for x` keeps `x -> t`, and the context statements of x at t become the next goals, in order. A goal that is obvious may be left out, so a proof often ends with `use`: Euclid in section 23 owes `Prime(q)` and `q > n`, and both follow from the lines above it. `use s, t for x, y` gives several witnesses at once.

**After `unique`.** Once the witness is given, `fix` takes any other application, with its context statements as facts, and the goal is that it equals the witness:

```
let a, b : Z where a + b = 3, a - b = 1
unique a, b by {
  use 2, 1 for a, b # 2 + 1 = 3 and 2 - 1 = 1
  fix a, b # any other pair
  a = 2 # adding the two facts gives 2a = 4
  b = 1
}
```

**When a proof ends.** A block proof ends when its goal follows from its lines. Writing the goal as the last line is allowed, as in section 20, but not needed.

### 20. Using facts

The goal says what to do next; the facts say what you have. Facts are everything above: context statements, earlier lines, definitions, and named proofs anywhere in the text.

| A fact says | Use it with | Textbook |
| --- | --- | --- |
| `let x where P; exists x` | `let fix x where P; exists x by fact` | "Let x be such an element" |
| `{ let fix x ...; phi }` | `by fact with t for x`, or just `by fact` | "Applying it to t" |
| `A or B` | `case A then { ... }`, `case B then { ... }` | "In the first case" |
| `if A then B`, and A | write B |  |
| `P` and `not P` | `absurd by P, not P` | "A contradiction" |

`with t for x` uses a block fact at the application `x -> t`. It names the variable, so the order does not matter. The fact's context statements at t become things to prove. Several substitutions happen at once: in `with r for a, d for b`, a value given for one variable is never substituted again for another. Citing a name cites what is known about it: `by D` unfolds the definition of D, and `by d` cites the context statements of d.

Lines have no labels. To cite a line, cite the variable it is about, as `by d` and `by K1` do. A claim line is about no single variable, so a claim you need later is either written inside the proof block, where it becomes a fact, or made a named fact with `def name : P by { ... }` (section 23). `with` may name any variable of a fact, including one inside a definition the fact uses: `by SeqLimit(s, L) with e/2 for e` in section 23 reaches the e inside `SeqLimit`. The texts of one document share their definitions and named facts.

A step inside an aggregate may use a fact that holds for every value of the aggregate's variable, so sums and sets can be compared term by term:

```
let fix X : Type
let fix H : Set(X -> Bool) where H is finite
let fix a, b : (X -> Bool) -> R where { let fix h in H; a(h) <= b(h) }
sum[h in H](a(h)) <= sum[h in H](b(h)) by a # term by term, for every h in H
```

A fact about variables in a different tree from the goal cannot be cited. An empty unrelated tree would prove anything, as section 6 showed.

**Both directions.** A step sees through a definition, so the goal `Even(n^2)` is the body of `Even` at $n^2$:

```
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
      absurd by Even(n^2) # n² is odd
    }
    Even(n)
  }
}
```

### 21. Induction

`P(n) by induction n { ... }` turns the goal into "P(0), and for every k, if P(k) then P(k + 1)":

```
let fix n : N
2 * sum[i in 1...n](i) = n * (n + 1) by induction n {
  2 * sum[i in 1...0](i) = 0 * 1 # both sides are 0
  fix k
  if 2 * sum[i in 1...k](i) = k * (k + 1) then {
    2 * sum[i in 1...k+1](i) = 2 * sum[i in 1...k](i) + 2 * (k + 1)
      = k * (k + 1) + 2 * (k + 1)
      = (k + 1) * (k + 2)
  }
}
```

The statement being proved need not be named: it is the goal with n left open. The step's variables are named by its first `fix`, here k. `induction` always means induction on how the object is built. On a finite set it adds one element at a time, so the goal becomes $P(\emptyset)$, and for every finite $T$ and every $a \notin T$, if $P(T)$ then $P(T \cup \{a\})$:

```
let fix A : Type
let fix S : Set(A) where S is finite
card(Set(S)) = 2^card(S) by induction S { # Set(S): the subsets of S
  card(Set(emptyset)) = 1 # the only subset of emptyset is emptyset
    = 2^0
  fix T, a # a finite T, and an a not in T
  if card(Set(T)) = 2^card(T) then {
    card(Set(T cup {a})) = 2 * card(Set(T)) # each subset of T, with or without a
      = 2^(card(T) + 1)
      = 2^card(T cup {a}) # a is not in T
  }
}
```

### 22. Reasons and gaps

After `by` come facts and names, or a reason word:

| Reason | Means |
| --- | --- |
| `by fact, name, ...` | These facts give the step |
| `by induction n` | Induction on n |
| `by library` | A standard result gives the step; a comment names it |
| `by ?` | A known gap, to be filled later; a comment names the source |
| `by computation` | A finite check or a calculation that a reader or a computer can carry out; a comment says what is computed |

`by ?` makes a long proof writable top-down: state the steps, leave the hard ones open, and come back. A result from a book that you take on trust is a gap with its source:

```
let fix X : Type
let fix H : Set(X -> Bool)
let fix C : Set(X) where C is finite
the number of patterns H cuts out on C is at most the Sauer bound by ? # UML Lemma 6.10
```

"Obvious" means obvious to a careful reader. If cancelling $g^2$ needs $g \ne 0$, and a reader might stop there, add the line.

### 23. Larger proofs

A theorem is a named proposition with a named proof:

```
def Lemma { ... } # the proposition
def lemma : Lemma by { ... } # its proof
```

The proof's goal is the whole proposition, so it starts by fixing its variables. Inside a proof, `def Name : P by { ... }` is a lemma that sees what is fixed above it. A named proof may be cited before it is written, as long as citations do not go in a circle, so the main argument can come first.

A chained `iff` is proved by implications that let every item reach every other:

```
A iff B iff C by {
  if A then B by lemmaAB
  if B then C by ?
  if C then A by ?
}
```

**Euclid**, the proposition of section 5. The witness comes last:

```
let fix n : N
let p : N where p > n, Prime(p)
exists p by {
  let M := n! + 1
  let fix q : N where Prime(q), divides(q, M); exists q by library # M >= 2 has a prime factor
  if q <= n then {
    divides(q, n!) # q is one of the factors of n!
    divides(q, 1) # q divides M and n!
    absurd by Prime(q) # q > 1 cannot divide 1
  }
  use q for p
}
```

**$\sqrt{2}$ is irrational**, as in section 3 with $x = p/q$:

```
let p, q : N where q >= 1, p^2 = 2 * q^2
not exists p, q by {
  fix p, q
  let g := gcd(p, q)
  let fix a, b : N where p = g * a, q = g * b, a and b are coprime
  exists a, b by library
  a^2 = 2 * b^2 # cancel g², which is not 0 since q >= 1
  divides(2, a) by library # 2 divides a², and 2 is prime
  let fix c : N where a = 2 * c; exists c by divides(2, a)
  b^2 = 2 * c^2
  divides(2, b) by library
  absurd # 2 divides both a and b, which are coprime
}
```

**The limit of a sum.** The proof's line order is the proposition's: e is fixed before the witness K, so K may depend on e, and n comes after it, so one K serves every n.

```
def SeqLimit(s : N -> R, L : R) {
  let fix e : R where e > 0
  let K : N where { let fix n : N where n >= K; |s(n) - L| < e }
  exists K
}
let fix s, t : N -> R
let fix L, M : R where SeqLimit(s, L), SeqLimit(t, M)
SeqLimit(lambda (n : N) { return s(n) + t(n) }, L + M) by {
  fix e
  let fix K1 : N where { let fix n : N where n >= K1; |s(n) - L| < e/2 }
  exists K1 by SeqLimit(s, L) with e/2 for e
  let fix K2 : N where { let fix n : N where n >= K2; |t(n) - M| < e/2 }
  exists K2 by SeqLimit(t, M) with e/2 for e
  use max(K1, K2) for K
  fix n
  |s(n) + t(n) - (L + M)| <= |s(n) - L| + |t(n) - M|
    < e/2 + e/2 by K1, K2
    = e
}
```

## Part IV. Theoretical background

Part IV is for readers who want the picture made precise, or want to connect it to what they already know. Nothing in Parts I to III depends on it.

### 24. The tree formalism

The context is a forest of variable trees together with a set of frozen levels. Each tree's levels follow the order of the `let`s, with `indep` placing a level higher. Every statement acts through two moves on nodes:

1. **prune a node:** delete it and everything below it. If its parent is on an unfrozen level and now has no children, prune the parent too. A parent on a frozen level stays, even with no children.
2. **fail a node:**
   - The node is a root: a claim is false.
   - The node is on a frozen level: fail its parent.
   - The node is on an unfrozen level: prune it.

| Statement | Effect |
| --- | --- |
| `let x : T` | Add a level: every node on the deepest level gets the children `x -> a` for every a in T. |
| `let y : T indep x` | Insert y's level just above x's, copying the part of the tree below under each new child. |
| `fix x` | Freeze x's level. |
| A judgement or proposition S | Join the trees S mentions. On the level of the deepest variable S mentions, fail every node where S is false. |
| `exists y` | Fail the root and every frozen node above y with nothing below it on y's level. |
| `not exists y` | Fail the root and every frozen node above y with something below it on y's level. |
| `unique y` | Fail the root and every frozen node above y without exactly one application of y below it. |
| Block `{ ... }` | Judge the block at each node of the deepest outer level it mentions: run its statements below that node, with the node as their root. The block is false at the node if a failure reaches it. Remove the inner levels, then act as a statement S. |

Roles fall out of where failures stop. If every level from the top down to a statement's deepest variable is frozen, a failure climbs to the root, so the statement is a claim. Otherwise it stops at the nearest unfrozen node and prunes it, so the statement is a context statement on that variable.

`exists` differs from a plain statement in one way: a frozen node with no children is a failure for `exists`, but not for a context statement. That is why section 5 could leave an empty branch under `x -> 2` until `exists y` came along.

A block's value is computed by the tree itself. It is false at an outer node exactly when a failure inside reaches that node, and no failure crosses the block's boundary. `not`, `and`, `or`, `if ... then` and `iff` combine these values node by node, and the result acts like a plain statement. A variable still unfixed at the end of a block that no `exists`, `not exists`, `unique` or `return` closes could never send a failure to the block's root, so the block would be true everywhere. That is why such a block is invalid.

### 25. Game semantics

Read a tree as a game between a Falsifier and a Verifier. Frozen levels are the Falsifier's moves ($\forall$), unfrozen levels the Verifier's ($\exists$), in the order of the levels, and each move sees the moves above it. Failing a frozen node means one Falsifier move wins, so the position above it is lost. Pruning an unfrozen node means the Verifier avoids that move. A claim holds exactly when the Verifier has a winning strategy, a choice of one surviving child at each unfrozen node. That is Hintikka's game semantics, and a strategy is a Skolem function.

The game explains why `indep` may only reorder. With `indep` you can ask for a Verifier move that sees some earlier moves but not others. If some order of the `let`s gives exactly that pattern, the game is an ordinary one. If none does, as in `let x; let z; let y indep z; let w indep x, y`, the Verifier becomes two players who cannot talk:

$$
\begin{pmatrix} \forall x\ \exists y \\ \forall z\ \exists w \end{pmatrix} \varphi
\;\equiv\;
\exists f\, \exists g\; \forall x\, \forall z\;\; \varphi(x,\, f(x),\, z,\, g(z))
$$

This is Henkin's branching quantifier. It can say things no first-order sentence can, such as "the domain is infinite". It also has no complete proof system, and a game may have no winner, so a claim and its negation can both fail. Telescope stays first-order by forbidding it.

### 26. Valid, false and invalid

A text can go wrong in two different ways. A **false** text is meaningful, and one of its claims fails: a failure reaches a root. An **invalid** text has no meaning at all, like a program with a type error. These are invalid: a branching use of `indep` (section 11), a variable left unfixed and unclosed at the end of a block (section 7), a use whose obligation does not follow from the lines above it (section 13), a variable that was never declared, and a type that cannot be determined. Fixing a false text means changing what it says; fixing an invalid one means changing how it is written.

### 27. Propositions as types

The lines of a text form a context $\Gamma$, and a claim $\varphi$ under it is a judgement $\Gamma \vdash \varphi$. $\Gamma$ is a telescope in de Bruijn's sense, a list in which each type may mention the variables before it, which is where the language takes its name. A path in the tree is a substitution $[x := a,\ y := b,\ \dots]$, and a context statement on x refines its type to $\{x : A \mid P(x)\}$.

`fix x` followed by $\varphi$ is the dependent product $\Pi$, the right adjoint of weakening; `exists x` is the truncated $\Sigma$, its left adjoint. A proposition is a type, and a proof is an element of it, so `P by p` says $\Gamma \vdash p : P$, and `def name : P by { ... }` names an element of P. A theorem is a dependent function from its fixed variables and their context to its conclusion, and `with t for x` applies it. Proofs do not change meaning, which is why a named proof may be cited before it is written.

### 28. Mapping to Lean

For readers who formalize, each construct has a close counterpart in Lean 4 with mathlib:

| Telescope | Logic and type theory | Lean |
| --- | --- | --- |
| `let x : T` | Judgement $\Gamma \vdash x : T$ | `(x : T)` |
| Context statement on unfixed x | Refinement type $\{x : A \mid P\,x\}$ | Hypothesis `(h : P x)` |
| `fix x`, then $\varphi$ | $\Pi$, $\forall$-introduction | `∀ x, P x → φ`; `intro x hx` |
| `exists x`, `unique x` | Truncated $\Sigma$, $\exists!$ | `∃ x, ...`, `∃! x, ...` |
| `let x := t` | A let-binding | `set x := t with hx` |
| `let fix x where P; exists x by h` | $\exists$-elimination | `obtain ⟨x, hx⟩ := h` |
| `with t for x` | $\forall$-elimination | `h t` |
| `use t for x` | $\exists$-introduction | `use t` |
| `if K then { ... }` | $\Rightarrow$-introduction | `intro hK` |
| `case P then { ... }` | $\lor$-elimination | `rcases`, `by_cases` |
| `if not P then { ...; absurd }` | Classical reductio | `by_contra` |
| `absurd by P, not P` | $\bot$ from a fact and its negation | `absurd h hn` |
| `def` without `return` | Predicate, $\lambda$-abstraction | `def Name ... : Prop := ...` |
| `def name : P by { ... }` | An element of P | `theorem name : P := by ...` |
| `Set[x : A where C](x)` | Comprehension | `{x : A \| C}` |

Lean's division is total, with $1/0 = 0$, so a faithful translation must keep Telescope's obligations, such as $x \ne 0$ for $1/x$, as explicit hypotheses.

**Background.** Telescopes come from de Bruijn (1991) and Martin-Löf type theory (1984), quantifiers as adjoints from Lawvere (1969), game semantics from Hintikka (1973), branching quantifiers from Henkin (1961), and refinement types from work such as Liquid Haskell (2014). Mizar, Isabelle/Isar and Naproche are earlier readable formal languages.

## Glossary

| Term | Meaning |
| --- | --- |
| Variable | A name that can represent objects of some type |
| Representation arrow, application | `x -> a`: x represents a. Choosing one arrow is an application of x |
| Variable tree | A tree with one level per variable, applications as nodes and dependencies as edges; the root is not an application |
| Separate trees | Variables never mentioned together live in different trees and are judged apart |
| Statement | One line, or one part of a line between `;` |
| Judgement, proposition | The two kinds of statement: a typing such as `x : R`, or something true or false such as `x > 0` |
| Context statement | A statement that trims the tree: it defines what a variable may be |
| Context | The context statements that define a variable |
| Claim statement | A statement that must hold on every remaining branch |
| Fix, frozen | `fix x` freezes x's level: its applications can no longer be removed |
| Block | Statements in braces that form one proposition, with their own variables |
| Lambda | A block with parameters |
| Goal, fact | In a proof, what is to be shown, and what is known |
| Witness | The application a proof chooses for an unfixed variable, `use t for x` |
| Obligation | What a statement needs in order to be defined, such as $t \ge 0$ for `sqrt(t)` |
| Absurd | The tree has no applications left; it proves any goal |
| Invalid | A text with no meaning, as opposed to a false one, such as a block with an unclosed variable or a use with an unmet obligation |
| Bool, Prop | Two values of data, and the type of propositions. A proposition is cast to a Bool only where a type asks for one |

| Written | Means |
| --- | --- |
| `let x : T`, `let x in S` | Add a level for x |
| `fix x`, `let fix x : T` | Freeze x's level ($\forall$) |
| `C`, `where C`, `;`, `,` | Statements, one at a time |
| `exists x`, `not exists x`, `unique x` | Some, none, or exactly one application left under every fixed one |
| `let y : T indep x` | Declare y without letting it depend on x |
| `{ ... }`, `lambda (params) { ... }` | A block, and a block with parameters |
| `let x := t`, `def P(...) { ... }` | A constant, and a named lambda |
| `let a(x : A) := t`, `a_n` | A function by its formula, and `a(n)` |
| `def f(...) -> T { ...; return t }` | A function giving a value; at most one t is allowed |
| `B[x in S where C](t)` | An aggregate over a fresh x |
| `(x : A) -> B(x)` | A dependent function type |
| `g circ f`, `times`, `cup`, `infty`, `emptyset` | Symbols, written as LaTeX names without the backslash |
| `# pseudo telescope` | A draft that settles the order first |
| `P by { ... }` | A proof of P |
| `use t for x`, `with t for x` | Give a witness, or use a fact at t |
| `if K then { ... }`, `case P then { ... }` | Assume K, or split into cases |
| `absurd`, `absurd by P, not P` | No applications are left |
| `by library`, `by induction n`, `by ?` | Reason words |
| `P[w ~ D](phi)`, `E[w ~ D](t)` | Probability and expectation, with w drawn from D |
| `by computation` | A reason word for a finite check or a calculation |

**Reserved words.** These cannot name a variable: `let`, `fix`, `exists`, `not`, `unique`, `and`, `or`, `if`, `then`, `iff`, `where`, `indep`, `in`, `lambda`, `def`, `return`, `by`, `use`, `with`, `for`, `case`, `absurd`, `induction`, `library`, `computation`, `true`, `false`, and the symbol names of section 15, such as `circ`, `times`, `cup`, `infty` and `emptyset`. Name an eigenvalue `lam`, not `lambda`.
