# Roadmap

## Ongoing work

* [X] [Coq](https://github.com/coq/coq)/[Yalla](https://github.com/olaure01/yalla) export
* [ ] LaTeX and image export
* [ ] user call to an [automated prover](https://github.com/wujuihsuan2016/LL_prover) (this includes some proof import)
* [ ] add cut rule ([issue #12](https://github.com/etiennecallies/click-and-collect/issues/12))
* [ ] explicit exchange rule (with colored backgrounds to follow instances of formulas) ([issue #11](https://github.com/etiennecallies/click-and-collect/issues/11))
* [ ] formula naming through (possibly recursive) equations (with click on name to unfold a definition inside a proof)
    ```
    𝔹 ::= (A ⊗ A) ⊸ (A ⊗ A)
    ℕ ::= !(A ⊸ A) ⊸ !(A ⊸ A)
    o ::= !o ⊸ o
    ```

## Other directions

* [ ] two-sided sequent calculus
* [ ] intuitionistic linear logic
* [ ] quantifiers ([issue #16](https://github.com/etiennecallies/click-and-collect/issues/16))
* [ ] auto-reverse mode: automatically apply reversible rules
* [ ] automatic detection of non-provable sequents (by call to sufficient conditions and to an automated prover)
* [ ] contexts as first-class objects ([issue #13](https://github.com/etiennecallies/click-and-collect/issues/13))
* [ ] cyclic linear logic (exchange restricted to circular shifts, requires to modify the definition of dual of a formula)
* [ ] additional tool for proof transformations (cut elimination, axiom expansion, reversing, focusing, substitution, etc.) ([issue #12](https://github.com/etiennecallies/click-and-collect/issues/12))
* [ ] back edges for regular proofs
* [ ] fixed-point connectives in formulas
* [ ] mix rules (note mix<sub>2</sub> can be faithfully simulated by adding `?(⊥⊗⊥)` in the context, and similarly for mix<sub>0</sub> with `?1`)
* [ ] export to proof-nets

# Examples

1. [A⊗B ⊢ B⊗A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97B+%E2%8A%A2+B%E2%8A%97A)
2. [(A⊗B)⊗C ⊢ A⊗(B⊗C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%97B%29%E2%8A%97C+%E2%8A%A2+A%E2%8A%97%28B%E2%8A%97C%29)
3. [A⊗(B⊸C) ⊢ B⊸(A⊗C)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28B%E2%8A%B8C%29+%E2%8A%A2+B%E2%8A%B8%28A%E2%8A%97C%29)
4. [A⊗(B⊕C) ⊢ (A⊗B)⊕(A⊗C)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28B%E2%8A%95C%29+%E2%8A%A2+%28A%E2%8A%97B%29%E2%8A%95%28A%E2%8A%97C%29)
5. [!(A&amp;B) ⊢ !A⊗!B](https://click-and-collect.linear-logic.org/?s=%21%28A%26B%29+%E2%8A%A2+%21A%E2%8A%97%21B)
6. [!A⊗!B ⊢ !(A&amp;B)](https://click-and-collect.linear-logic.org/?s=%21A%E2%8A%97%21B%E2%8A%A2%21%28A%26B%29)
7. [!A⊗!B ⊢ !(A⊗B)](https://click-and-collect.linear-logic.org/?s=%21A%E2%8A%97%21B+%E2%8A%A2+%21%28A%E2%8A%97B%29)
8. [A⊗(A⊸A) ⊢ A⊗!(A⊸A)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28A%E2%8A%B8A%29+%E2%8A%A2+A%E2%8A%97%21%28A%E2%8A%B8A%29)
9. [!(!A⊸B), !(!B⊸C) ⊢ !A⊸C](https://click-and-collect.linear-logic.org/?s=%21%28%21A%E2%8A%B8B%29%2C+%21%28%21B%E2%8A%B8C%29+%E2%8A%A2+%21A%E2%8A%B8C)
10. [A⊗A⊸A⊗A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97A%E2%8A%B8A%E2%8A%97A)
11. [!(A⊸A)⊸!(A⊸A)](https://click-and-collect.linear-logic.org/?s=%21%28A%E2%8A%B8A%29%E2%8A%B8%21%28A%E2%8A%B8A%29)
12. [((A⊸R)⊸R)⊗((B⊸R)⊸R) ⊢ ((A⊗B)⊸R)⊸R](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8R%29%E2%8A%B8R%29%E2%8A%97%28%28B%E2%8A%B8R%29%E2%8A%B8R%29+%E2%8A%A2+%28%28A%E2%8A%97B%29%E2%8A%B8R%29%E2%8A%B8R)
13. [((A⊸R)⊸R)⊕((B⊸R)⊸R) ⊢ ((A⊕B)⊸R)⊸R](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8R%29%E2%8A%B8R%29%E2%8A%95%28%28B%E2%8A%B8R%29%E2%8A%B8R%29+%E2%8A%A2+%28%28A%E2%8A%95B%29%E2%8A%B8R%29%E2%8A%B8R)
14. [((A⊸?B)⊸A)⊸?A](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8%3FB%29%E2%8A%B8A%29%E2%8A%B8%3FA)
15. [!(A⅋B)⊸(?!?A⅋?!?B)](https://click-and-collect.linear-logic.org/?s=%21%28A%E2%85%8BB%29%E2%8A%B8%28%3F%21%3FA%E2%85%8B%3F%21%3FB%29)
16. [⊢ ?A, ?(B⅋B), ?(A<sup>⊥</sup>⅋B<sup>⊥</sup>), ?(⊥⊗⊥)](https://click-and-collect.linear-logic.org/?s=%E2%8A%A2+%3FA%2C+%3F%28B%E2%85%8BB%29%2C+%3F%28A%5E%E2%85%8BB%5E%29%2C+%3F%28%E2%8A%A5%E2%8A%97%E2%8A%A5%29)
17. [((((0⊸1)⊸1)⊸0)⊸0)⊸1](https://click-and-collect.linear-logic.org/?s=%28%28%28%280%E2%8A%B81%29%E2%8A%B81%29%E2%8A%B80%29%E2%8A%B80%29%E2%8A%B81)
18. [(((A⊗⊤)&(B⊗⊤))⊸0)⊸((A⊸A')⊕(B⊸B'))](https://click-and-collect.linear-logic.org/?s=%28%28%28A%E2%8A%97%E2%8A%A4%29%26%28B%E2%8A%97%E2%8A%A4%29%29%E2%8A%B80%29%E2%8A%B8%28%28A%E2%8A%B8A%27%29%E2%8A%95%28B%E2%8A%B8B%27%29%29)


