# Formula Definitions

* **Goal:** provide short names for compound formulas, and rely on the same mechanism to manipulate infinite formulas described through recursive equations
    ```
    𝔹 ::= (A ⊗ A) ⊸ (A ⊗ A)
    ℕ ::= !(A ⊸ A) ⊸ !(A ⊸ A)
    o ::= !o ⊸ o
    ```
* **Interface:**
  * provide a list of fields to input expressions of the shape `name ::= formula`
  * `name` can be "defined" only once
  * clicking on an atom `name` (or dual `name`<sup>⊥</sup>) which is a defined name unfolds the definition once (or its dual)
  * possibilities for _unfold_ rule display:
    * _implicit_: in place unfold as for implicit exchange
    * _explicit_: this _unfold_ rule might be displayed differently from others with dashed line for example
* **Code:**
  * register an association table `(name, formula)` according to input definitions by the user
  * add _unfold rule_ with premise ⊢ Γ, A, Δ and conclusion ⊢ Γ, X, Δ, and with premise ⊢ Γ, A<sup>⊥</sup>, Δ and conclusion ⊢ Γ, X<sup>⊥</sup>, Δ if `(X, A)` is a registered definition
  * _unfold_ has priority over _axiom_: clicking on X in ⊢ X, X<sup>⊥</sup> unfolds X if X is defined rather than applying an axiom rule (axiom rule is reachable through clicking on the turnstile)
  * define an unfolding function on sequents to call provability checks and automated prover
    * no unfolding of definitions
    * eliminate cycles in definitions (by erasure) and unfold the obtained restricted definition set
  * generalize context of promotion rules to formulas defined as a `?` formula (this may require to do a finite unfolding of a possibly cyclic set of definitions)
  * `Coq` export
    * non-recursive definitions using `Notation`: allows implicit use of definitions, entails some automatic folding
    * non-recursive definitions using `Definition`: explicit `unfold` matches use of _unfold_ rule
    * recursive definitions: _to be investigated_, maybe using a co-inductive definition of formulas
* **Possible Extensions**:
  * automatic folding a formula A into X if a definition `X ::= A` is detected
    * what if two definitions `X ::= A` and `Y ::= A`?
    * if we have both `ℕ ::= !(A ⊸ A) ⊸ !(A ⊸ A)` and `𝕃 ::= !(A ⊸ A) ⊸ !(A ⊸ A) ⊸ !(A ⊸ A)`, do we want unfolding of `𝕃` to give `!(A ⊸ A) ⊸ ℕ`?

# Cut Rule
* **Discussion:** [issue #12](https://github.com/etiennecallies/click-and-collect/issues/12)
* **Goal:** integrate cut rule in proof construction
* **Interface:**
  * activate cut rule through option
  * in cut mode, sequents are displayed as `⊢ . E , F , G , H .` where both `,` and `.` are clickable
  * click on active `,` or `.` opens a pop-up asking for a cut formula `A`
  * the cut rule is applied in the following shape with context split at clicking point
    ```
    ⊢ . Γ , A .      ⊢ . A^ , Δ .
    ─────────────────────────────
            ⊢ . Γ , Δ .
    ```
* **Code:**
  * add a constructor to `proof`: `Cut_proof of formula list * formula * formula list * proof * proof`
  * [`Coq` export](https://github.com/etiennecallies/click-and-collect/issues/12#issuecomment-817115777)
    * define two installation modes for `NanoYalla`
    * one binding to [`Yalla`](https://perso.ens-lyon.fr/olivier.laurent/yalla/) and providing a certified proof of cut admissibility
    * one which is autonomous but introduces cut admissibility as an axiom

# Explicit Exchange

* **Discussion:** [issue #11](https://github.com/etiennecallies/click-and-collect/issues/11)
* **Goal:** display explicit exchange rules in the interface
* **Code:** provided as an option
* **Interface:**
  * drag and drop is restricted to hypotheses of proofs (if applied inside a proof, reset proof to this point)
  * a drag and drop operation on a sequent which is not premise of an explicit exchange rule generates an exchange rule
  * a drag and drop operation on a sequent which is premise of an explicit exchange rule does not generate a new rule and updates the permutation
* **Options / Choices:**
  * mention the permutation in the rule name
  * use explicit exchange rules of the shape `⊢ Γ, A, Δ, Σ` <-> `⊢ Γ, Δ, A, Σ` (thus matching each drag and drop operation)
  * add colors to follow occurrences

# Cyclic Proofs

* **Goal:** dealing with infinite proofs through back edges connecting a proof leaf to an identical sequent met previously during proof construction
* **Interface:** drag and drop a turnstile symbol to another sequent which is equal (not up to permutation since permutation is meaningful) and lower in the proof (this has to be checked)