# [[Examples]]

# [[Enhancement Proposals]]

# Roadmap

## Testing Phase (available soon)


## Near Future

* [ ] request to an [automated prover](https://github.com/wujuihsuan2016/LL_prover)
* [ ] add cut rule ([issue #12](https://github.com/etiennecallies/click-and-collect/issues/12))
* [ ] LaTeX export with [implicit exchange rule](https://github.com/etiennecallies/click-and-collect/wiki/Enhancement-Proposals#implicit-exchange) (matching what is on the screen)
* [ ] explicit exchange rule (with colored backgrounds to follow instances of formulas) ([issue #11](https://github.com/etiennecallies/click-and-collect/issues/11))
* [ ] [formula naming](https://github.com/etiennecallies/click-and-collect/wiki/Enhancement-Proposals#formula-definitions) through (possibly recursive) equations (with click on name to unfold a definition inside a proof)
    ```
    𝔹 ::= (A ⊗ A) ⊸ (A ⊗ A)
    ℕ ::= !(A ⊸ A) ⊸ !(A ⊸ A)
    o ::= !o ⊸ o
    ```

## Other directions

* [ ] two-sided sequent calculus
* [ ] intuitionistic linear logic
* [ ] quantifiers ([issue #16](https://github.com/etiennecallies/click-and-collect/issues/16))
* [ ] contexts as first-class objects ([issue #13](https://github.com/etiennecallies/click-and-collect/issues/13))
* [ ] cyclic linear logic (exchange restricted to circular shifts, requires to modify the definition of dual of a formula)
* [ ] additional tool for proof transformations (cut elimination, axiom expansion, reversing, focusing, substitution, etc.) ([issue #12](https://github.com/etiennecallies/click-and-collect/issues/12))
* [ ] [back edges for regular proofs](https://github.com/etiennecallies/click-and-collect/wiki/Enhancement-Proposals#cyclic-proofs)
* [ ] fixed-point connectives in formulas
* [ ] mix rules (note mix<sub>2</sub> can be faithfully simulated by adding `?(⊥⊗⊥)` in the context, and similarly for mix<sub>0</sub> with `?1`)
* [ ] export to proof-nets
