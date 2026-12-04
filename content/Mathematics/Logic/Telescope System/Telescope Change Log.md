# Telescope change log

Changes to the Telescope spec, newest first. Each entry lists the changes from the version before it.

## 0.4.1 (2026-12-04)

A small release from the Yoneda test and daily use. Changes from 0.4.0:

**Notation**

- `x := t` is now `let x := t`, so a name is always introduced with `let`, like any other declaration. `def Name(params) { body }` means `let Name := lambda (params) { body }`. This breaks 0.4.0 texts, and the spec, the SLT text and the Yoneda text are updated (section 12).
- Code is plain ASCII. A symbol is written as its LaTeX name without the backslash: `circ`, `times`, `cup`, `infty`, `emptyset`, and in the same way for any other symbol. These names are reserved. Math in prose keeps its symbols (section 15).
- Composition is `g circ f`, "first f, then g". `;` separates statements and never composes (section 15).
- `let a(n : N) := t` names a function by its formula, as a `def` with `return t`, and `a_n` means `a(n)`, with `a_(n + 1)` for a longer index. An underscore is never part of a name (section 12).

**Types and definitions**

- Dependent function types: `(x : A) -> B(x)`, and a lambda or `def` may name a value type that mentions its parameters (section 15).
- A value body may contain claim lines before `return`. They are facts for the lines below, so an obligation can cite its reason (section 13).
- Parts form a structure through a predicate on the parts, such as `IsFunctor(Fob, Fmor)` (section 15).
- A document may fix its own notation for names its field uses differently, in a notation paragraph at the top (section 15).

**Clarifications**

- In `let fix x, y : T where C`, C comes after both declarations and may mention either (section 10).
- `with r for a, d for b` substitutes all at once (section 20).

**Considered and left out**

- `such that` and `s.t.` as other spellings of `where`. `s.t` would clash with component access.
- A rule for the category of sets. Category theory stays out of the spec, and a document names it in its own notation paragraph.

**Open questions for 0.5.0**

- A constructor syntax for structures, such as `Functor(ob: ..., mor: ...)`.
- Whether `with` may instantiate a variable that a `def` captured, so that shared `let fix` lines can serve several named facts.
- The two open questions of 0.4.0, about `exists` before any `fix`, are still open.

## 0.4.0 (2026-12-02)

0.4.0 is a rewrite around one picture, the variable tree. It keeps the insights of 0.3.0 but explains every rule with the tree, and treats Telescope as a language being designed, not implemented. Changes from 0.3.0:

**Structure and purpose**

- Four parts: I Core (sections 1–9), II Additional features (10–17), III Proof writing (18–23), IV Theoretical background (24–28), and a glossary. The change log is now a separate document.
- The core uses only `let`, `fix`, statements, `;`, `exists`, `not exists`, `unique`, blocks and `lambda`. Lambda and scoping are part of the core; `let fix`, `where`, `,`, `:=` and `def` are shorthand introduced in Part II.
- The goal is daily use: a cleaner version of one's own argument or a textbook's, without ambiguity. Any unambiguous mathematics may appear inside a statement, such as `f is continuous on [a, b]`; Telescope fixes only the structure around it.
- Telescope no longer compiles to Lean. Lean appears only in section 28 as a mapping, and nothing in Parts I to III depends on it.

**The variable tree**

- A variable represents values. `x -> a` is a representation arrow, and choosing one is an application of x. The variable tree has one level per variable in the order of the `let`s, applications as nodes and dependencies as edges. The root is not an application.
- `fix x` freezes x's level. Every statement acts through two moves: prune removes an unfixed application, and fail sends a failure up through frozen levels. A claim is false when a failure reaches the root. Section 24 gives the effect of each statement, including `not exists` and `unique`.
- Variables never mentioned together live in separate trees and are judged apart, replacing 0.3.0's linked groups and factors.
- `exists y` with nothing fixed above y prunes the unfixed applications above it that have no y below, and fails only at the root. Section 9 lists this as a common mistake when a `fix` is in the wrong place.
- `absurd` now means the tree has no applications left.

**Terms**

- Statements are classified by kind (judgement or proposition) and by role (context statement or claim statement). A context statement belongs to a context, the collection of statements that defines a variable; a claim statement must hold.
- Renamed from 0.3.0: condition → context statement; assertion → claim statement; arrow → representation arrow or application; open and closed → unfixed and fixed (frozen); linked group → tree.
- A text can be false (a claim fails) or invalid (it has no meaning, like a type error). Part IV keeps the two apart.

**New syntax**

- `let y : T indep x where C` declares y after x without letting it depend on x. It may name several variables, and is allowed only when it amounts to a reordering of the `let`s, which rules out branching quantifiers and keeps Telescope first-order.

**Removed or simplified**

- The Lean-specific rules of 0.3.0 are gone from the spec: the Bool casts, currying, the ENat cast, `by lean { ... }`, and mathlib naming as a requirement. Numbers are written as a mathematician would, with a type written only where a reader could take it two ways.
- `by unfold D` is now `by D`.
- `Prob[S ~ D^m](φ)` and the measure-theoretic `Prob` and `Integral` definitions are no longer part of the spec; probability is written as on paper.
- "Building a full system" is replaced by the open questions below.

**Notation**

- Code comments start with `#`, with a single space before it and no alignment.

**Revisions after the newcomer test**

- A block has a truth value at each application of the variables above it: it is false there when a failure inside reaches the block's root, and no failure crosses its boundary. `not`, `and`, `or` and `iff` combine these values (sections 7 and 24).
- An unfixed variable declared in a block must be closed by `exists`, `not exists`, `unique` or `return`, or the text is invalid (section 7).
- An unmet obligation makes a text invalid, not false. Parameters may carry `where`, as in `def mean(s : N -> R, n : N where n >= 1)`, and each use owes the condition. Standard functions carry their usual domain conditions, such as `sup` owing a nonempty, bounded set (section 13).
- Probability and expectation are aggregates over a measure: `P[w ~ D](φ)` and `E[w ~ D](t)`, with samples `S ~ D^m`. Markov's inequality is rewritten in this form (sections 15 and 17).
- Bool and Prop are different types. A proposition is cast to a Bool only where a function's type asks for one, as in `lambda (n : N) -> Bool { return ... }`. The diagonal proof is fixed to match (sections 15 and 19).
- A set used as a type means its elements, and a structure its carrier. `let x in S` and `let fix x in S where C` are added to the shorthand table (sections 10 and 15).
- Proofs: after `use`, the owed context statements are the next goals, in order, and obvious ones may be left out. `use s, t for x, y` gives several witnesses, a proof ends when its goal follows, and a chain of `iff` means all items are equivalent (sections 18 and 19).
- Lines have no labels. A line is cited through its variable or as a named fact, `with` may reach variables inside the definitions a fact uses, and the texts of one document share their named facts (section 20).
- Induction on a finite set is shown with an example, and `by computation` is added as a reason word (sections 21 and 22).
- Small fixes: curried application (section 8), the number rule reads every number in the largest type its statement uses and includes $\mathbb{N} \cup \{\infty\}$, tuples `A^n` (section 15), informal content may not bind variables (section 16), Bolzano–Weierstrass in the gallery, and a list of reserved words in the glossary.
- After the recheck: the closing rule covers only variables still unfixed at the end of a block. Each operation is read in the smallest number type that holds its operands, so $\mathbb{N} \cup \{\infty\}$ and $\mathbb{R}$ meet in the extended reals. A declared variable hides a standard name with the same spelling, such as P. A claim line needed later goes inside the proof block or becomes a named fact, and a step inside an aggregate may use a fact that holds for every value of its variable (sections 7, 15, 20, 21 and 24).

**Open questions for 0.4.0**

- With nothing fixed, `exists y` can prune variables above y and hide a misplaced `fix`. Should the docs forbid this pattern rather than warn about it?
- An `exists` before any fix that empties a whole tree builds an inconsistent context. Is that invalid?

## 0.3.0 (2026-11-28)

0.3.0 adds the proof layer and puts the language and the proofs in one spec: Part I (the language), Part II (proofs) and an appendix (theory, Lean, building a full system, glossary). Changes from 0.2.0, including the fixes from the 0.3.0 stress test and the SLT test:

**Core rules**

- `x := t` has one meaning: `let x where x = t; fix x`, a closed constant, so a wrong fact about x fails. A goal that names a term this way passes the name to its proof.
- `use t for x` gives a witness for the goal's open x, as Lean's `use`; x's conditions at t become obligations. A block fact is applied with `with t for x` only; there is no positional `with t`.
- `absurd` replaces the statement `false`. It says the whole context has no arrows left, closes any goal, and is proved by `absurd by P, not P`, as Lean's `absurd h hn`, or bare when obvious. `false` stays only as a Bool value.
- A proof block is the one block that continues its goal's context, so it makes the goal's moves.
- `return y` owes at most one y; the function is defined where one exists.
- `B[x in S where C](t)` applies B to the whole family of values of `{ let x in S; C; return t }`.
- `A; B`, `A, B` and a top-level `A and B` are the same: statement A, then statement B.
- A line that ends in `where` or `,` continues on the next, so a long list of conditions takes one indented line each, with no `;`.
- In a proof, a statement with no reason must follow in one obvious step; outside a proof, an assertion with no `by` is stated without proof.

**Types and terms**

- Restored from 0.2.0: the Bool cast through function results, `lambda e, d: t`, the Finset-to-Set cast and elements of a set used as the larger type, and pairs `(a, b)`. An ascription makes its type expected inside the term.
- Parameters curry as in Lean: `f(a, b)` is `f(a)(b)`. N is cast to ENat. A Bool used as a proposition means `b = true`.
- `Finset[a, b]` is `Finset[x : X where x = a or x = b](x)`, and `Set[a, b]` the same.
- `inf` and `sup` in R owe a nonempty, bounded set.

**Proofs**

- `by unfold D` unfolds a definition; `by Name` cites a fact or proof. Named proofs may be cited before they are written.
- `induction` may leave its motive unnamed, and works on a Finset as Lean's `Finset.induction`.
- All proof keywords are listed in one place. A textbook gap is `by ?` with its source in a comment.

**Examples and scope**

- Prob and Integral are ordinary definitions over mathlib in the probability example; `Prob[S ~ D^m](φ)`, the probability over m independent draws from D, is sugar for Prob over the product measure, shown by one example; its details come in a later version. New short examples cover precedence, set operations by mathlib names, unbundled algebra (which assumes the group axioms and proves that a left inverse is a right one), pushing `not` through a block and logically equal lines that differ in meaning.
- Layout: generics get their own paragraph in section 3, and section 4 is split into 4.1 Aggregates, 4.2 Sets, 4.3 Types, 4.4 Numbers and 4.5 Library names. Code blocks hold one snippet each, and long `where` lists are written one condition per line.
- Building a full system adds recursion and user inductive types, user infix with structures, and a translator, all deferred.

## 0.2.0 (2026-11-25)

0.2.0 is a rewrite. The spec is now short (about six pages), builds up in complexity, and shows technical detail through examples rather than rules. Changes from 0.1.2:

**Structure and purpose**

- The spec states two purposes: stating existing mathematics clearly, and readable formalization, where Telescope is to Lean what Python is to C.
- New layout: 1 A first statement, 2 Order is meaning, 3 The pieces of a block, 4 Definitions, 5 Sums, sets and other aggregates, 6 Types and numbers, 7 Examples, 8 Under the hood, 9 Building a full system, 10 Cheat sheet. The terms tables and the separate pseudocode, zero-order and Lean sections of 0.1.2 are folded into these.
- The flow of a block is introduce, refine, assert. A line about an unfixed variable is a condition; a line starting with `exists`, `not exists` or `unique`, or whose variables are all fixed, is an assertion. Line order is quantifier order.

**Introducing and refining**

- `let x in S` is added as the readable form of `let x : T`; with `S : Set(A)` it means `let x : A`, then `x in S`.
- `where` attaches conditions to the line it ends, as in `let fix e in R where e > 0` or `exists d where …`.
- `def D := t` names a term, where `:=` means "is defined as", as in Lean. `=` is always a proposition and `let` only introduces variables, so all naming is done by `def`; like any `def`, it captures its context and may mention fixed variables. `let x : T where x = t` keeps its meaning as a variable with one value. Section 3.1 introduces the form, and a "Named terms" paragraph in section 4 describes it as a definition with no parameters. `def D : T := t` gives the named term a type, and `t` is read with `T` expected, so the usual casts apply.
- Every term must be defined where it is used (`1/x` needs `x != 0` above it).

**Asserting and formulas**

- Within one `exists`, variables fixed before the witness are given and those introduced after it are quantified inside, so one witness must serve all of them.
- A `fix x` after `exists x` keeps every condition written above it; to quantify afresh, open a new block.
- `<=>` chains pair by pair, so `A <=> B <=> C` makes all three equivalent. Chained comparisons such as `0 < e < 1` expand pair by pair, as in Python.
- A block in braces is itself a proposition and may be a condition, a hypothesis after `where`, or an operand of a connective.
- `exists consistency` asks whether some truth assignment of the unfixed `Prop` atoms meets every proposition so far. It replaces the bare `exists`, `not exists` and `unique` of 0.1.2 and seals nothing.

**Definitions**

- A definition without `return` is a proposition: it holds when the arguments meet the body's conditions and every assertion in the body holds, so `Prime(1)` is false.
- A definition with `return` gives a value and a proposition. `return y` of a variable requires `unique y` to be provable.
- Parameters are variables: a parameter receives the argument with all its values, and the caller's variable never changes. A condition on a parameter or a generic, or a `fix` followed by a condition in the body, is a precondition that each call proves. Without `fix`, the condition makes the function partial.
- Generics are declared in angle brackets, `def f<X : Type>(…)`, and are usually inferred; `f<X>(…)` writes them out. They replace 0.1.2's implicit parameters.
- Terms: `lambda x: t`, a lambda with conditions (`lambda h where h != 0: …`), which is partial, `lambda e, d: t` as shorthand for nested lambdas, and `if c then a else b`. Passing a partial function is allowed when every use stays inside its domain.
- A file's top-level lines are its theorem; several theorems in one file are each wrapped in braces.

**Aggregates**

- Square brackets open a fresh context for an aggregate: `B[x in S where C](t)` means introduce, refine, then apply B to every value t takes. The variable is bound and takes no part in the quantifier order.
- `Set[x in S where C](t)` is the one set-builder form. Aggregates include `range`, `Set`, `exists`, `unique`, `card`, `sum`, `prod`, `inf` and `sup`. `sum` and `prod` count once per point of the context.
- `a...b` is the integers from a to b, replacing `a..b`.

**Types and numbers**

- `Bool` is added, and a proposition becomes a `Bool` wherever one is expected. The cast passes through function results, so a `Set(A)` becomes an `A -> Bool` where one is expected. Pairs are written `(a, b)`, with components `z.1` and `z.2`.
- `A^n` is `Fin(n) -> A`, indexed from 0, so tuple entries are applications and tuples are built with `lambda`. A matrix is a tuple of rows. `R^n` carries the Euclidean norm.
- Numbers form the tower $\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}$ (written N, Z, Q, R, C), with reserved names and automatic upward casts. A `Finset` is cast to a `Set`, and an element of a set used as a type is cast to the larger type. Types are never guessed.
- Casting is as in Lean: arithmetic happens in the largest number type among its parts, and where nothing determines it the type is written, as in `(card(S) : Q) / card(W)`.
- Arithmetic: `mod`, `|x|` and `divides(a, b)` are added, with precedence `^`, then `*`, `/`, `mod`, then `+`, `-`. `/` is not defined on N or Z, and `a - b` on N needs `b <= a`. `ceil` and `floor` take R and give Z. `card(S)` needs `Finite(S)`.
- Names not defined in the file refer to Lean's mathlib and only need to look like mathlib's names.

**Examples**

- New examples include drafts turned into statements, Cantor, Bolzano–Weierstrass, uniqueness up to order, the fundamental theorem of algebra, Zorn's lemma, a derivative with the mean value theorem, a symmetric-matrix eigenvalue, graph connectedness, probability (two dice, Markov's inequality, the strong law of large numbers) and the VC dimension.
- Probability is written with events as sets, `Prob(P, S)` and `Integral(P, X)`. As an extension, `Prob[x ~ P](φ)`, `E[x ~ P](t)` and `P^m` are available.

**Theory and Lean**

- Under the hood: a block says $\Gamma \vdash \varphi$. Each variable is a map $\Omega \to A$ from the combinations of values that $\Gamma$ generates, $\Gamma$ is a telescope in de Bruijn's sense, and $\Omega$ is an iterated $\Sigma$-type. A table relates each construct to type theory and to Lean, and a background note gives references.
- Translation runs both ways, from Telescope to Lean and back, and an LLM may help in either direction without changing the meaning.

**Scope**

- Proofs are out of scope for 0.2.0; `P by { … }` remains a sketch.
- Building a full system lists what a full implementation must still decide: grammar, types, definedness, definitions, translation details, proofs, filters, binders with parameters, structures and a prelude.

## 0.1.2 (2026-11-24)

- The spec is split into a core (sections 1 to 4) and advanced features (sections 5 to 8), followed by pseudocode, examples and the Lean connection.
- A block is described as $\Gamma \vdash \varphi$. Statements are named by side: introductions, context propositions and fixes build the context, and asserted propositions and range assertions are the assertions. Propositions are open, closed or ground. A terms table is added (1.1).
- The scope of a variable's values is renamed its range, a subset of its codomain. "Scope" now means name visibility only.
- The rules are stated where they apply (1.1, 2.1, 3.3, 3.4, 5.1) instead of as a numbered list.
- Zero-order statements are added (section 4): ground propositions, atoms as `Prop` variables, and bare range assertions for consistency.
- Definitions use braces: `def Name(params) { … }` replaces `def Name(params) := …`.
- A nested block is now an executed anonymous definition, `def() { … }()`, with the bare `{ … }` as shorthand.
- A named `def` sees only its parameters and earlier definitions, never file-scope variables.
- Value definitions `def f(…) -> T { return t }` and function terms `lambda x: t` are added. A definition without parameters may drop its parentheses.
- `Prop` is a type of truth values, and `Set(A)` is `A -> Prop`.
- Binders `sum`, `prod`, `inf`, `sup` and `Set` are added in the form `B[x in S](body)`. Bound variables are not introductions.
- `<=>`, chained comparisons, precedence and parentheses are specified.
- Parameters may carry `where` propositions, which become proof obligations at each use.
- Dependent function types, products, type abbreviations, sets as types, `Finset` and implicit parameters are added.
- Pseudocode, marked `# pseudo telescope` and never compiled, is added for rough drafts (section 9).
- The Lean table gains a Python column and rows for the new constructs, and the top-level block compiles to `theorem`.
- The examples are rewritten and trimmed, and a continuity versus uniform continuity example is added.

## 0.1.1 (2026-11-21)

- `final` is renamed `fix`.
- `exists` and `not exists` no longer close a variable: they are range propositions, and the variable stays open after them. `unique` is added.
- The `final exists` and `final not exists` forms are removed.
- The `where` clause is restricted: it only follows let, fix or a range proposition, never introduces a variable, and its conditions are ordinary predicates.
- Variables are introduced only by `let`; fixing or counting a name that was never introduced is an error. `let fix` is added for introducing and fixing in one statement.
- A type can only be written on `let`, and may be left out when it is clear from use. An undetermined or ambiguous type makes a block invalid.
- Lines are now called statements, and a sequence of statements a block. Judgement lines are split into propositions and range propositions; context lines that narrow a variable are now called predicates.
- A block now asserts all of its judgements together, instead of compiling to a single chain of quantifiers.
- `jug` is renamed `def`. Statements outside any definition are top-level code and form the file's top-level block, which is where theorems are written. Top-level variables live in the file scope.

## 0.1.0 (2026-11-06)

- Initial version.
