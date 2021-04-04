# Roadmap

* [ ] [Coq](https://github.com/coq/coq)/[Yalla](https://github.com/olaure01/yalla) export
* [ ] LaTeX export
* [ ] call to an [automated prover](https://github.com/wujuihsuan2016/LL_prover)
* [ ] add cut rule ([issue #12](https://github.com/etiennecallies/click-and-collect/issues/12))
* [ ] cyclic linear logic (exchange restricted to circular shifts)
* [ ] explicit exchange rule (with colored backgrounds to follow instances of formulas) ([issue #11](https://github.com/etiennecallies/click-and-collect/issues/11))
* [ ] formula naming through (possibly recursive) equations `Φ ::= (A ⊗ A) ⊸ (A ⊗ A)` (with click on name to unfold in proofs)
* [ ] back edges for regular proofs
* [ ] mix rules

# Examples

* [A⊗B ⊢ B⊗A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97B+%E2%8A%A2+B%E2%8A%97A)
* [(A⊗B)⊗C ⊢ A⊗(B⊗C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%97B%29%E2%8A%97C+%E2%8A%A2+A%E2%8A%97%28B%E2%8A%97C%29)
* [A⊗(B⊸C) ⊢ B⊸(A⊗C)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28B%E2%8A%B8C%29+%E2%8A%A2+B%E2%8A%B8%28A%E2%8A%97C%29)
* [A⊗(B⊕C) ⊢ (A⊗B)⊕(A⊗C)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28B%E2%8A%95C%29+%E2%8A%A2+%28A%E2%8A%97B%29%E2%8A%95%28A%E2%8A%97C%29)
* [!(A&amp;B) ⊢ !A⊗!B](https://click-and-collect.linear-logic.org/?s=%21%28A%26B%29+%E2%8A%A2+%21A%E2%8A%97%21B)
* [!A⊗!B ⊢ !(A&amp;B)](https://click-and-collect.linear-logic.org/?s=%21A%E2%8A%97%21B%E2%8A%A2%21%28A%26B%29)
* [!A⊗!B ⊢ !(A⊗B)](https://click-and-collect.linear-logic.org/?s=%21A%E2%8A%97%21B+%E2%8A%A2+%21%28A%E2%8A%97B%29)
* [A⊗(A⊸A) ⊢ A⊗!(A⊸A)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28A%E2%8A%B8A%29+%E2%8A%A2+A%E2%8A%97%21%28A%E2%8A%B8A%29)
* [!(!A⊸B), !(!B⊸C) ⊢ !A⊸C](https://click-and-collect.linear-logic.org/?s=%21%28%21A%E2%8A%B8B%29%2C+%21%28%21B%E2%8A%B8C%29+%E2%8A%A2+%21A%E2%8A%B8C)
* [((A⊸R)⊸R)⊗((B⊸R)⊸R) ⊢ ((A⊗B)⊸R)⊸R](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8R%29%E2%8A%B8R%29%E2%8A%97%28%28B%E2%8A%B8R%29%E2%8A%B8R%29+%E2%8A%A2+%28%28A%E2%8A%97B%29%E2%8A%B8R%29%E2%8A%B8R)
* [((A⊸R)⊸R)⊕((B⊸R)⊸R) ⊢ ((A⊕B)⊸R)⊸R](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8R%29%E2%8A%B8R%29%E2%8A%95%28%28B%E2%8A%B8R%29%E2%8A%B8R%29+%E2%8A%A2+%28%28A%E2%8A%95B%29%E2%8A%B8R%29%E2%8A%B8R)
* [((A⊸?B)⊸A)⊸?A](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8%3FB%29%E2%8A%B8A%29%E2%8A%B8%3FA)
* [!(A⅋B)⊸(?!?A⅋?!?B)](https://click-and-collect.linear-logic.org/?s=%21%28A%E2%85%8BB%29%E2%8A%B8%28%3F%21%3FA%E2%85%8B%3F%21%3FB%29)
* [⊢ ?A, ?(B⅋B), ?(A^⅋B^), ?(⊥⊗⊥)](https://click-and-collect.linear-logic.org/?s=%E2%8A%A2+%3FA%2C+%3F%28B%E2%85%8BB%29%2C+%3F%28A%5E%E2%85%8BB%5E%29%2C+%3F%28%E2%8A%A5%E2%8A%97%E2%8A%A5%29)
* [((((0⊸1)⊸1)⊸0)⊸0)⊸1](https://click-and-collect.linear-logic.org/?s=%28%28%28%280%E2%8A%B81%29%E2%8A%B81%29%E2%8A%B80%29%E2%8A%B80%29%E2%8A%B81)
* [(((A⊗⊤)&(B⊗⊤))⊸0)⊸((A⊸A')⊕(B⊸B'))](https://click-and-collect.linear-logic.org/?s=%28%28%28A%E2%8A%97%E2%8A%A4%29%26%28B%E2%8A%97%E2%8A%A4%29%29%E2%8A%B80%29%E2%8A%B8%28%28A%E2%8A%B8A%27%29%E2%8A%95%28B%E2%8A%B8B%27%29%29)


