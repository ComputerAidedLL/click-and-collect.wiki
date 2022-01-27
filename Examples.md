# Basic Properties

## Multiplicatives

* [A⊗B ⊢ B⊗A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97B+%E2%8A%A2+B%E2%8A%97A) ≈ [A⅋B ⊢ B⅋A](https://click-and-collect.linear-logic.org/?s=A%E2%85%8BB+%E2%8A%A2+B%E2%85%8BA) (commutativity)
* [(A⊗B)⊗C ⊢ A⊗(B⊗C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%97B%29%E2%8A%97C+%E2%8A%A2+A%E2%8A%97%28B%E2%8A%97C%29) ≈ [A⅋(B⅋C) ⊢ (A⅋B)⅋C](https://click-and-collect.linear-logic.org/?s=A%E2%85%8B%28B%E2%85%8BC%29+%E2%8A%A2+%28A%E2%85%8BB%29%E2%85%8BC) ≈ [A⊸B⊸C ⊢ A⊗B⊸C](https://click-and-collect.linear-logic.org/?s=A%E2%8A%B8B%E2%8A%B8C+%E2%8A%A2+A%E2%8A%97B%E2%8A%B8C) (associativity)
* [A⊗(B⊗C) ⊢ (A⊗B)⊗C](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28B%E2%8A%97C%29+%E2%8A%A2+%28A%E2%8A%97B%29%E2%8A%97C) ≈ [(A⅋B)⅋C ⊢ A⅋(B⅋C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%85%8BB%29%E2%85%8BC+%E2%8A%A2+A%E2%85%8B%28B%E2%85%8BC%29) ≈ [A⊗B⊸C ⊢ A⊸B⊸C](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97B%E2%8A%B8C+%E2%8A%A2+A%E2%8A%B8B%E2%8A%B8C) (associativity)
* [A ⊢ A⊗1](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+A%E2%8A%971) ≈ [A⅋⊥ ⊢ A](https://click-and-collect.linear-logic.org/?s=A%E2%85%8B%E2%8A%A5+%E2%8A%A2+A) ≈ [1⊸A ⊢ A](https://click-and-collect.linear-logic.org/?s=1%E2%8A%B8A+%E2%8A%A2+A) (unit)
* [A⊗1 ⊢ A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%971+%E2%8A%A2+A) ≈ [A ⊢ A⅋⊥](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+A%E2%85%8B%E2%8A%A5) ≈ [A ⊢ 1⊸A](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+1%E2%8A%B8A) (unit)
* [(A⊸B)⊗C ⊢ A⊸(B⊗C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%B8B%29%E2%8A%97C+%E2%8A%A2+A%E2%8A%B8%28B%E2%8A%97C%29) ≈ [(A⅋B)⊗C ⊢ A⅋(B⊗C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%85%8BB%29%E2%8A%97C+%E2%8A%A2+A%E2%85%8B%28B%E2%8A%97C%29) (linear distributivity)
* [A⊸A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%B8A) ≈ [A<sup>⊥</sup>⅋A](https://click-and-collect.linear-logic.org/?s=A%5E%E2%85%8BA) (identity)
* [A⊸B, B⊸C ⊢ A⊸C](https://click-and-collect.linear-logic.org/?s=A%E2%8A%B8B%2C+B%E2%8A%B8C+%E2%8A%A2+A%E2%8A%B8C) (composition)
* [A⊗(A⊸B) ⊢ B](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28A%E2%8A%B8B%29+%E2%8A%A2+B) (evaluation)

## Additives

* [A&amp;B ⊢ B&amp;A](https://click-and-collect.linear-logic.org/?s=A%26B+%E2%8A%A2+B%26A) ≈ [A⊕B ⊢ B⊕A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%95B+%E2%8A%A2+B%E2%8A%95A) (commutativity)
* [(A&amp;B)&amp;C ⊢ A&amp;(B&amp;C)](https://click-and-collect.linear-logic.org/?s=%28A%26B%29%26C+%E2%8A%A2+A%26%28B%26C%29) ≈ [A⊕(B⊕C) ⊢ (A⊕B)⊕C](https://click-and-collect.linear-logic.org/?s=A%E2%8A%95%28B%E2%8A%95C%29+%E2%8A%A2+%28A%E2%8A%95B%29%E2%8A%95C) (associativity)
* [A&amp;(B&amp;C) ⊢ (A&amp;B)&amp;C](https://click-and-collect.linear-logic.org/?s=A%26%28B%26C%29+%E2%8A%A2+%28A%26B%29%26C) ≈ [(A⊕B)⊕C ⊢ A⊕(B⊕C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%95B%29%E2%8A%95C+%E2%8A%A2+A%E2%8A%95%28B%E2%8A%95C%29) (associativity)
* [A ⊢ A&amp;⊤](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+A%26%E2%8A%A4) ≈ [A⊕0 ⊢ A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%950+%E2%8A%A2+A) (unit)
* [A&amp;⊤ ⊢ A](https://click-and-collect.linear-logic.org/?s=A%26%E2%8A%A4+%E2%8A%A2+A) ≈ [A ⊢ A⊕0](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+A%E2%8A%950) (unit)
* [A ⊢ A&amp;A](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+A%26A) ≈ [A⊕A ⊢ A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%95A+%E2%8A%A2+A) (idempotency)
* [A&amp;B ⊢ A](https://click-and-collect.linear-logic.org/?s=A%26B+%E2%8A%A2+A) ≈ [A ⊢ A⊕B](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+A%E2%8A%95B) (projection / injection)
* [A ⊢ ⊤](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+%E2%8A%A4) ≈ [0 ⊢ A](https://click-and-collect.linear-logic.org/?s=0+%E2%8A%A2+A) (terminal / initial)
* [A⊕(B&amp;C) ⊢ (A⊕B)&amp;(A⊕C)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%95%28B%26C%29+%E2%8A%A2+%28A%E2%8A%95B%29%26%28A%E2%8A%95C%29)  ≈ [(A&amp;B)⊕(A&amp;C) ⊢ A&amp;(B⊕C)](https://click-and-collect.linear-logic.org/?s=%28A%26B%29%E2%8A%95%28A%26C%29+%E2%8A%A2+A%26%28B%E2%8A%95C%29)

## Exponentials

* [!A ⊢ A](https://click-and-collect.linear-logic.org/?s=%21A+%E2%8A%A2+A) ≈ [A ⊢ ?A](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+%3FA) (dereliction)
* [!A ⊢ !!A](https://click-and-collect.linear-logic.org/?s=%21A+%E2%8A%A2+%21%21A) ≈ [??A ⊢ ?A](https://click-and-collect.linear-logic.org/?s=%3F%3FA+%E2%8A%A2+%3FA) (digging)
* [!A ⊢ !?!A](https://click-and-collect.linear-logic.org/?s=%21A+%E2%8A%A2+%21%3F%21A) ≈ [?!?A ⊢ ?A](https://click-and-collect.linear-logic.org/?s=%3F%21%3FA+%E2%8A%A2+%3FA)
* [!?!?A ⊢ !?A](https://click-and-collect.linear-logic.org/?s=%21%3F%21%3FA+%E2%8A%A2+%21%3FA) ≈ [?!A ⊢ ?!?!A](https://click-and-collect.linear-logic.org/?s=%3F%21A+%E2%8A%A2+%3F%21%3F%21A)
* [!?!A ⊢ !?A](https://click-and-collect.linear-logic.org/?s=%21%3F%21A+%E2%8A%A2+%21%3FA) ≈ [?!A ⊢ ?!?A](https://click-and-collect.linear-logic.org/?s=%3F%21A+%E2%8A%A2+%3F%21%3FA)
* [!?!A ⊢ ?!A](https://click-and-collect.linear-logic.org/?s=%21%3F%21A+%E2%8A%A2+%3F%21A) ≈ [!?A ⊢ ?!?A](https://click-and-collect.linear-logic.org/?s=%21%3FA+%E2%8A%A2+%3F%21%3FA)

## Multiplicative-Additive Interactions

* [A⊗(B⊕C) ⊢ (A⊗B)⊕(A⊗C)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28B%E2%8A%95C%29+%E2%8A%A2+%28A%E2%8A%97B%29%E2%8A%95%28A%E2%8A%97C%29) ≈ [(A⅋B)&amp;(A⅋C) ⊢ A⅋(B&amp;C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%85%8BB%29%26%28A%E2%85%8BC%29+%E2%8A%A2+A%E2%85%8B%28B%26C%29) ≈ [(A⊸B)&amp;(A⊸C) ⊢ A⊸(B&amp;C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%B8B%29%26%28A%E2%8A%B8C%29+%E2%8A%A2+A%E2%8A%B8%28B%26C%29) ≈ [(A⊸C)&amp;(B⊸C) ⊢ A⊕B⊸C](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%B8C%29%26%28B%E2%8A%B8C%29+%E2%8A%A2+A%E2%8A%95B%E2%8A%B8C) (distributivity)
* [(A⊗B)⊕(A⊗C) ⊢ A⊗(B⊕C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%97B%29%E2%8A%95%28A%E2%8A%97C%29+%E2%8A%A2+A%E2%8A%97%28B%E2%8A%95C%29) ≈ [A⅋(B&amp;C) ⊢ (A⅋B)&amp;(A⅋C)](https://click-and-collect.linear-logic.org/?s=A%E2%85%8B%28B%26C%29+%E2%8A%A2+%28A%E2%85%8BB%29%26%28A%E2%85%8BC%29) ≈ [A⊸(B&amp;C) ⊢ (A⊸B)&amp;(A⊸C)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%B8%28B%26C%29+%E2%8A%A2+%28A%E2%8A%B8B%29%26%28A%E2%8A%B8C%29) ≈ [A⊕B⊸C ⊢ (A⊸C)&amp;(B⊸C)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%95B%E2%8A%B8C+%E2%8A%A2+%28A%E2%8A%B8C%29%26%28B%E2%8A%B8C%29) (distributivity)
* [A⊗0 ⊢ 0](https://click-and-collect.linear-logic.org/?s=A%E2%8A%970+%E2%8A%A2+0) ≈ [⊤ ⊢ A⅋⊤](https://click-and-collect.linear-logic.org/?s=%E2%8A%A4+%E2%8A%A2+A%E2%85%8B%E2%8A%A4) ≈ [⊤ ⊢ A⊸⊤](https://click-and-collect.linear-logic.org/?s=%E2%8A%A4+%E2%8A%A2+A%E2%8A%B8%E2%8A%A4) ≈ [⊤ ⊢ 0⊸A](https://click-and-collect.linear-logic.org/?s=%E2%8A%A4+%E2%8A%A2+0%E2%8A%B8A) (absorption)
* [0 ⊢ A⊗0](https://click-and-collect.linear-logic.org/?s=0+%E2%8A%A2+A%E2%8A%970) ≈ [A⅋⊤ ⊢ ⊤](https://click-and-collect.linear-logic.org/?s=A%E2%85%8B%E2%8A%A4+%E2%8A%A2+%E2%8A%A4) ≈ [A⊸⊤ ⊢ ⊤](https://click-and-collect.linear-logic.org/?s=A%E2%8A%B8%E2%8A%A4+%E2%8A%A2+%E2%8A%A4) ≈ [0⊸A ⊢ ⊤](https://click-and-collect.linear-logic.org/?s=0%E2%8A%B8A+%E2%8A%A2+%E2%8A%A4) (absorption)
* [A⊗(B&amp;C) ⊢ (A⊗B)&amp;(A⊗C)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28B%26C%29+%E2%8A%A2+%28A%E2%8A%97B%29%26%28A%E2%8A%97C%29) ≈ [(A⅋B)⊕(A⅋C) ⊢ A⅋(B⊕C)](https://click-and-collect.linear-logic.org/?s=%28A%E2%85%8BB%29%E2%8A%95%28A%E2%85%8BC%29+%E2%8A%A2+A%E2%85%8B%28B%E2%8A%95C%29)

## Exponential-Multiplicative Interactions

* [!A ⊢ !A⊗!A](https://click-and-collect.linear-logic.org/?s=%21A+%E2%8A%A2+%21A%E2%8A%97%21A) ≈ [?A⅋?A ⊢ ?A](https://click-and-collect.linear-logic.org/?s=%3FA%E2%85%8B%3FA+%E2%8A%A2+%3FA) (contraction)
* [!A ⊢ 1](https://click-and-collect.linear-logic.org/?s=%21A+%E2%8A%A2+1) ≈ [⊥ ⊢ ?A](https://click-and-collect.linear-logic.org/?s=%E2%8A%A5+%E2%8A%A2+%3FA) (weakening)
* [!(A⊸B) ⊢ !A⊸!B](https://click-and-collect.linear-logic.org/?s=%21%28A%E2%8A%B8B%29+%E2%8A%A2+%21A%E2%8A%B8%21B) (promotion)
* [!A⊗!B ⊢ !(A⊗B)](https://click-and-collect.linear-logic.org/?s=%21A%E2%8A%97%21B+%E2%8A%A2+%21%28A%E2%8A%97B%29) ≈ [?(A⅋B) ⊢ ?A⅋?B](https://click-and-collect.linear-logic.org/?s=%3F%28A%E2%85%8BB%29+%E2%8A%A2+%3FA%E2%85%8B%3FB) (monoidality)
* [1 ⊢ !1](https://click-and-collect.linear-logic.org/?s=1+%E2%8A%A2+%211) ≈ [?⊥ ⊢ ⊥](https://click-and-collect.linear-logic.org/?s=%3F%E2%8A%A5+%E2%8A%A2+%E2%8A%A5) (unit monoidality)
* [?(!A⊗!B) ⊢ ?!(A⊗B)](https://click-and-collect.linear-logic.org/?s=%3F%28%21A%E2%8A%97%21B%29+%E2%8A%A2+%3F%21%28A%E2%8A%97B%29) ≈ [!?(A⅋B) ⊢ !(?A⅋?B)](https://click-and-collect.linear-logic.org/?s=%21%3F%28A%E2%85%8BB%29+%E2%8A%A2+%21%28%3FA%E2%85%8B%3FB%29)
* [!?!A⊗!?!B ⊢ !?!(A⊗B)](https://click-and-collect.linear-logic.org/?s=%21%3F%21A%E2%8A%97%21%3F%21B+%E2%8A%A2+%21%3F%21%28A%E2%8A%97B%29) ≈ [?!?(A⅋B) ⊢ ?!?A⅋?!?B](https://click-and-collect.linear-logic.org/?s=%3F%21%3F%28A%E2%85%8BB%29+%E2%8A%A2+%3F%21%3FA%E2%85%8B%3F%21%3FB)
* [1 ⊢ !?1](https://click-and-collect.linear-logic.org/?s=1+%E2%8A%A2+%21%3F1) ≈ [?!⊥ ⊢ ⊥](https://click-and-collect.linear-logic.org/?s=%3F%21%E2%8A%A5+%E2%8A%A2+%E2%8A%A5)
* [1 ⊢ !(X^⅋X)](https://click-and-collect.linear-logic.org/?s=1+%E2%8A%A2+%21%28X%5E%E2%85%8BX%29) ≈ [?(X⊗X^) ⊢ ⊥](https://click-and-collect.linear-logic.org/?s=%3F%28X%E2%8A%97X%5E%29+%E2%8A%A2+%E2%8A%A5) (pseudo second-order encoding)
* [!(X^⅋X) ⊢ 1](https://click-and-collect.linear-logic.org/?s=%21%28X%5E%E2%85%8BX%29+%E2%8A%A2+1) ≈ [⊥ ⊢ ?(X⊗X^)](https://click-and-collect.linear-logic.org/?s=%E2%8A%A5+%E2%8A%A2+%3F%28X%E2%8A%97X%5E%29) (pseudo second-order encoding)

## Exponential-Additive Interactions

* [!A⊕!B ⊢ !(A⊕B)](https://click-and-collect.linear-logic.org/?s=%21A%E2%8A%95%21B+%E2%8A%A2+%21%28A%E2%8A%95B%29) ≈ [?(A&amp;B) ⊢ ?A&amp;?B](https://click-and-collect.linear-logic.org/?s=%3F%28A%26B%29+%E2%8A%A2+%3FA%26%3FB) (monoidality)
* [?A⊕?B ⊢ ?(A⊕B)](https://click-and-collect.linear-logic.org/?s=%3FA%E2%8A%95%3FB+%E2%8A%A2+%3F%28A%E2%8A%95B%29) ≈ [!(A&amp;B) ⊢ !A&amp;!B](https://click-and-collect.linear-logic.org/?s=%21%28A%26B%29+%E2%8A%A2+%21A%26%21B) (monoidality)
* [?(!A⊕!B) ⊢ ?!(A⊕B)](https://click-and-collect.linear-logic.org/?s=%3F%28%21A%E2%8A%95%21B%29+%E2%8A%A2+%3F%21%28A%E2%8A%95B%29) ≈ [!?(A&amp;B) ⊢ !(?A&amp;?B)](https://click-and-collect.linear-logic.org/?s=%21%3F%28A%26B%29+%E2%8A%A2+%21%28%3FA%26%3FB%29)
* [?!(?A⊕?B) ⊢ ?(!?A⊕!?B)](https://click-and-collect.linear-logic.org/?s=%3F%21%28%3FA%E2%8A%95%3FB%29+%E2%8A%A2+%3F%28%21%3FA%E2%8A%95%21%3FB%29) ≈ [!(?!A&amp;?!B) ⊢ !?(!A&amp;!B)](https://click-and-collect.linear-logic.org/?s=%21%28%3F%21A%26%3F%21B%29+%E2%8A%A2+%21%3F%28%21A%26%21B%29)

## Exponential-Multiplicative-Additive Interactions

* [!(A&amp;B) ⊢ !A⊗!B](https://click-and-collect.linear-logic.org/?s=%21%28A%26B%29+%E2%8A%A2+%21A%E2%8A%97%21B) ≈ [?A⅋?B ⊢ ?(A⊕B)](https://click-and-collect.linear-logic.org/?s=%3FA%E2%85%8B%3FB+%E2%8A%A2+%3F%28A%E2%8A%95B%29) (exponential isomorphism)
* [!A⊗!B ⊢ !(A&amp;B)](https://click-and-collect.linear-logic.org/?s=%21A%E2%8A%97%21B%E2%8A%A2%21%28A%26B%29) ≈ [?(A⊕B) ⊢ ?A⅋?B](https://click-and-collect.linear-logic.org/?s=%3F%28A%E2%8A%95B%29+%E2%8A%A2+%3FA%E2%85%8B%3FB) (exponential isomorphism)
* [!⊤ ⊢ 1](https://click-and-collect.linear-logic.org/?s=%21%E2%8A%A4+%E2%8A%A2+1) ≈ [⊥ ⊢ ?0](https://click-and-collect.linear-logic.org/?s=%E2%8A%A5+%E2%8A%A2+%3F0) (unit exponential isomorphism)
* [1 ⊢ !⊤](https://click-and-collect.linear-logic.org/?s=1+%E2%8A%A2+%21%E2%8A%A4) ≈ [?0 ⊢ ⊥](https://click-and-collect.linear-logic.org/?s=%3F0+%E2%8A%A2+%E2%8A%A5) (unit exponential isomorphism)
* [!A⊗!B ⊢ !(!A&amp;!B)](https://click-and-collect.linear-logic.org/?s=%21A%E2%8A%97%21B+%E2%8A%A2+%21%28%21A%26%21B%29) (Seely condition)
* [A⊕B ⊢ !(A⊸X)⊸!(B⊸X)⊸X](https://click-and-collect.linear-logic.org/?s=A%E2%8A%95B+%E2%8A%A2+!(A%E2%8A%B8X)%E2%8A%B8!(B%E2%8A%B8X)%E2%8A%B8X) (pseudo second-order encoding)
* [!(A⊸A⊕B)⊸!(B⊸A⊕B)⊸A⊕B ⊢ A⊕B](https://click-and-collect.linear-logic.org/?s=%21%28A%E2%8A%B8A%E2%8A%95B%29%E2%8A%B8%21%28B%E2%8A%B8A%E2%8A%95B%29%E2%8A%B8A%E2%8A%95B+%E2%8A%A2+A%E2%8A%95B) (pseudo second-order encoding)

# Datatypes

## Booleans

* [A⊗A⊸A⊗A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97A%E2%8A%B8A%E2%8A%97A) (multiplicative Booleans)
  * [true](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97A%E2%8A%B8A%E2%8A%97A&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJSCC8%2FPl15o2cdBQSb4YZcxhmXAc51ccjjCsG2aTjqo3uH20pPJTwn8eE9mJnAi9q3MUXBvMaCdWVe01YvCvbsjrT38%2Fl3KnhNVhSOQ3ORb5%2FArdA88n9cj8di%2BY66hknkG%2BDdM9Nk0iNXl8V%2BOU4Z4HelgFg6bapZ1GGMeCZOqMYoFKm%2BAmmeeVmMdaid5mIC37QiC3D1W2LnxKf54%2BypVYXmGcAk2U23XQRBMEQEk2MYgqPnirL%2FBGPfRkcj2CYGs1mIl%2F0BOKFDyVz9aUDaN8hBTFEGvxvUyliPOvWj9DzNu)
  * [false](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97A%E2%8A%B8A%E2%8A%97A&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJSCC8%2FPl15o2cdBQSb4YZcxhmXAc51ccjjCsG2aTjqo3uH20pPJTwn8eE9mJnAi9q3MUXBvMaCdWVe01YvCvbsjrT38%2Fl3KnhNVhSOQ3ORb5%2FArdA88n9cj8di%2BY66hknkG%2BDdM9Nk0iNXl8V%2BOU4Z4HelgFg6bapZ1GGMeCZOqMYoFKm%2BAmmeeVmMdaid5mIC37QiC3D1W2LnxKf54%2BypVDheb4GEMFF4bWpUSFsyJknNpmy5fflkkHZkU3Hz0HgZeZAKfNnGAuKpIgb8JEZnu5yaEJaqNEip%2Bwc7Aqvvk%2F8PLlvo%3D)
* [1⊕1](https://click-and-collect.linear-logic.org/?s=1%E2%8A%951) (additive Booleans)
  * [true](https://click-and-collect.linear-logic.org/?s=1%E2%8A%951&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJSCC9DBYzFTgPDI%2FoCNGAdae0PRzP%2FMdnl98gFbKiWOAVD81VFPUkSyXLTtXP8P2Z0a%2BORqLMAgPWPQoh9uqRpSwb%2BE15xC4rx%2Fu48nKArcCSpfXFjIykrYGL6ZKS8%2BhLd3hTYeoyT%2FVbKMFpBZYKfpmwr%2BBzAC)
  * [false](https://click-and-collect.linear-logic.org/?s=1%E2%8A%951&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJSCC9DBYzFTgPDI%2FoCNGAdae0PRzP%2FMdnl98gFbKiWOAVD81VFPUkSyXLTtXP8P2Z0a%2BORqLBzSWtAspVe4717WCz2eGzWwSzYdS8audM0u44DwYslv5zYgbJjmhRxV5AZa8UM3D6MbjNuRdywL5jgU9Cv99r8N6A%3D%3D)

## Church Natural Numbers

* [!(A⊸A)⊸!(A⊸A)](https://click-and-collect.linear-logic.org/?s=%21%28A%E2%8A%B8A%29%E2%8A%B8%21%28A%E2%8A%B8A%29)
  * [3 + 2](https://click-and-collect.linear-logic.org/?s=N&n=N%2C%21%28A+-o+A%29+-o+%21%28A+-o+A%29&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslN0vePncDNqmC0%2BGDWpnpdCAR6c9SAGSHm%2BINkWc5Q3HIet8H7TEueaM45N9snzWuCvJsZ%2BYLrPBDXmBqb6lW2zqf2axPe0tOLZkDitMqnGIbTCB1CHmmKuHzGLj5LGDIH45Vr6I2iTTEuCgTzbRxAAOmBBjZRPp2fssqFG4J8VMmdDOLnxQmisDk6XcqdwgucV%2B5Udgy6uNuRNfhaHv7CNetVrhhqZ7KMrR2%2BymlCiIfczlBhUNZGZfLtRn%2BRlXQhsWgmXdSqGYBBjwB4f0t5Xm4oSz%2BDMVb4O6dX8POIQ2B1t%2BWi%2Fe%2Bt%2BoTJ2u1qT%2BsFIKAQNMtWEwE8MqwQvZnr4nODed6NWREEJPl5WpkSDqB%2BzUN3m4L%2F8JwxNsCdVc72YS%2FUec5foDl6i%2FVoy6Q%2Box9LVIOwnMRd0hEIdvCShubvWKmDQ1%2Fgvub%2BVMpAHJud%2FCr4AAJSxGjMbkY8IjG8cqmUaa1%2B0wfWXNBDjBpOnv12LqbyM%2F93Jt5mLNq76r%2FxbrJpSOHQdxli%2FB%2FpazSNIe%2FLXPdgBWQRv8CPvSSfXBJTjA%2BSVI4W%2F71JD5cgmXqSrdw4d4KVuBCCCPvVKS%2B4kn4RetR2EV%2FVKAlwLmBjQlLS0OsTv3aN7OvztZ83ztj8S698vPBHkMMghCcP03O%2BLzljXxQhU9z%2F2cC0l%2FazrbGbK0rxuYsFbXl9HSJq62yl8bq0X4wM4X0oDnMVIxr5qV0fAEhEEoWFV4JnCd8V0uovwS%2B0aCnkXYOpOlOV3AKhXqSJvtV0op8KEmqAQiP5cjf1xI3m8wQZjvYLCXO6KH5%2F6Hd02oPIqlfv4e8K0%3D)

## Binary Lists

* [!(A⊸A)⊸!(A⊸A)⊸!(A⊸A)](https://click-and-collect.linear-logic.org/?s=%21%28A%E2%8A%B8A%29%E2%8A%B8%21%28A%E2%8A%B8A%29%E2%8A%B8%21%28A%E2%8A%B8A%29)

# Translations

## Decorations

* [A⊸!B⊸A](https://click-and-collect.linear-logic.org/?s=A%E2%8A%B8%21B%E2%8A%B8A) (K combinator)
* [(A⊸B⊸C)⊸(A⊸B)⊸!A⊸C](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%B8B%E2%8A%B8C%29%E2%8A%B8%28A%E2%8A%B8B%29%E2%8A%B8%21A%E2%8A%B8C) (S combinator)
* [((A⊸?B)⊸A)⊸?A](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8%3FB%29%E2%8A%B8A%29%E2%8A%B8%3FA) (Peirce's law)

## Girard's Encodings

* [!A⊸!B⊸A](https://click-and-collect.linear-logic.org/?s=%21A%E2%8A%B8%21B%E2%8A%B8A) (K combinator)
* [!(!A⊸!B⊸C)⊸!(!A⊸B)⊸!A⊸C](https://click-and-collect.linear-logic.org/?s=%21%28%21A%E2%8A%B8%21B%E2%8A%B8C%29%E2%8A%B8%21%28%21A%E2%8A%B8B%29%E2%8A%B8%21A%E2%8A%B8C) (S combinator)
* [!(!A⊸B), !(!B⊸C) ⊢ !A⊸C](https://click-and-collect.linear-logic.org/?s=%21%28%21A%E2%8A%B8B%29%2C+%21%28%21B%E2%8A%B8C%29+%E2%8A%A2+%21A%E2%8A%B8C) (composition)

## Double Negation Translations

* [A ⊢ (A⊸R)⊸R](https://click-and-collect.linear-logic.org/?s=A+%E2%8A%A2+%28A%E2%8A%B8R%29%E2%8A%B8R)
* [((A⊸R)⊸R)⊸R ⊢ A⊸R](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8R%29%E2%8A%B8R%29%E2%8A%B8R+%E2%8A%A2+A%E2%8A%B8R)
* [((A⊸R)⊸R)⊗((B⊸R)⊸R) ⊢ ((A⊗B)⊸R)⊸R](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8R%29%E2%8A%B8R%29%E2%8A%97%28%28B%E2%8A%B8R%29%E2%8A%B8R%29+%E2%8A%A2+%28%28A%E2%8A%97B%29%E2%8A%B8R%29%E2%8A%B8R)
* [((A⊸R)⊸R)⊕((B⊸R)⊸R) ⊢ ((A⊕B)⊸R)⊸R](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8R%29%E2%8A%B8R%29%E2%8A%95%28%28B%E2%8A%B8R%29%E2%8A%B8R%29+%E2%8A%A2+%28%28A%E2%8A%95B%29%E2%8A%B8R%29%E2%8A%B8R)

# Intuitionistic vs. Classical Linear Provabilities

* [(A⊸(0⊸B)⊸A')⊸((A⊸A')⊸0)⊸B'](https://click-and-collect.linear-logic.org/?s=%28A%E2%8A%B8%280%E2%8A%B8B%29%E2%8A%B8A%27%29%E2%8A%B8%28%28A%E2%8A%B8A%27%29%E2%8A%B80%29%E2%8A%B8B%27) (Schellinx' formula)
* [((A⊸A')⊸0)⊸A⊗⊤](https://click-and-collect.linear-logic.org/?s=%28%28A%E2%8A%B8A%27%29%E2%8A%B80%29%E2%8A%B8A%E2%8A%97%E2%8A%A4) (Lafont's formula)
* [((((0⊸1)⊸1)⊸0)⊸0)⊸1](https://click-and-collect.linear-logic.org/?s=%28%28%28%280%E2%8A%B81%29%E2%8A%B81%29%E2%8A%B80%29%E2%8A%B80%29%E2%8A%B81) (Wu's formula)
* [(((A⊗⊤)&(B⊗⊤))⊸0)⊸((A⊸A')⊕(B⊸B'))](https://click-and-collect.linear-logic.org/?s=%28%28%28A%E2%8A%97%E2%8A%A4%29%26%28B%E2%8A%97%E2%8A%A4%29%29%E2%8A%B80%29%E2%8A%B8%28%28A%E2%8A%B8A%27%29%E2%8A%95%28B%E2%8A%B8B%27%29%29) (Laurent's formula)

# Miscellaneous

* [A⊗(A⊸A) ⊢ A⊗!(A⊸A)](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%28A%E2%8A%B8A%29+%E2%8A%A2+A%E2%8A%97%21%28A%E2%8A%B8A%29) (variant on Beffara's formula)
* [⊢ ?A, ?(B⅋B), ?(A<sup>⊥</sup>⅋B<sup>⊥</sup>), ?(⊥⊗⊥)](https://click-and-collect.linear-logic.org/?s=%E2%8A%A2+%3FA%2C+%3F%28B%E2%85%8BB%29%2C+%3F%28A%5E%E2%85%8BB%5E%29%2C+%3F%28%E2%8A%A5%E2%8A%97%E2%8A%A5%29) (lcm of 1 and 2)
* [⊢ ?(A⅋A), ?(B⅋B⅋B), ?(A<sup>⊥</sup>⅋B<sup>⊥</sup>), ?(⊥⊗⊥)](https://click-and-collect.linear-logic.org/?s=%E2%8A%A2+%3F%28A%E2%85%8BA%29%2C+%3F%28B%E2%85%8BB%E2%85%8BB%29%2C+%3F%28A%5E%E2%85%8BB%5E%29%2C+%3F%28%E2%8A%A5%E2%8A%97%E2%8A%A5%29) (lcm of 2 and 3)
* [?(A<sup>⊥</sup>⊕A)](https://click-and-collect.linear-logic.org/?s=%3F%28A%5E%E2%8A%95A%29)
* [⊢ (1⅋1)⊗⊥, ?(?1⊗?1)](https://click-and-collect.linear-logic.org/?s=%E2%8A%A2+%281%E2%85%8B1%29%E2%8A%97%E2%8A%A5%2C+%3F%28%3F1%E2%8A%97%3F1%29)
* [A⊗!(A⊸A⊗A)⊗!(A⊸1) ⊢ 1](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%21%28A%E2%8A%B8A%E2%8A%97A%29%E2%8A%97%21%28A%E2%8A%B81%29+%E2%8A%A2+1)
* [A⊗!(A⊸A⊗A)⊗!(A⊸1) ⊢ (A⊗!(A⊸A⊗A)⊗!(A⊸1))⊗(A⊗!(A⊸A⊗A)⊗!(A⊸1))](https://click-and-collect.linear-logic.org/?s=A%E2%8A%97%21%28A%E2%8A%B8A%E2%8A%97A%29%E2%8A%97%21%28A%E2%8A%B81%29+%E2%8A%A2+%28A%E2%8A%97%21%28A%E2%8A%B8A%E2%8A%97A%29%E2%8A%97%21%28A%E2%8A%B81%29%29%E2%8A%97%28A%E2%8A%97%21%28A%E2%8A%B8A%E2%8A%97A%29%E2%8A%97%21%28A%E2%8A%B81%29%29)
* [?((A⊕A<sup>⊥</sup>)⊗(((B⊗B)⊕B<sup>⊥</sup>)⅋((B⊗B)⊕B<sup>⊥</sup>)))](https://click-and-collect.linear-logic.org/?s=%3F%28%28A%E2%8A%95A%5E%29%E2%8A%97%28%28%28B%E2%8A%97B%29%E2%8A%95B%5E%29%E2%85%8B%28%28B%E2%8A%97B%29%E2%8A%95B%5E%29%29%29)

# Recursive Types

* [o with o ::= !o⊸o](https://click-and-collect.linear-logic.org/?s=o&n=o%2C%21o%E2%8A%B8o) (untyped λ-calculus)
  * [identity](https://click-and-collect.linear-logic.org/?s=o&n=o%2C%21o%E2%8A%B8o&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslSub4UdC6wcpw%2BxPIisUM%2FDU96uPUsSW4WGq29bgUwwGLR5eRh%2BVD8DkMojLvBUaM6QT1Jmah2RSdgTk5pB3DOxBPjy61PwJv0%2B0wyl6st1gMFVaf5x1C68jfjbWYAU6LVh3%2B72VO%2B%2FEp2w2%2B8pPFYzveamY6bd85%2F2Di%2BdLA9ylo9ziP9pDJ4JGMGifQrnCDw5TLk7EzGfQy34%2BlTeWDjOvtQUkfs427d4hovqK8TmWtHNDKv6oD8A%3D)
  * [Ω](https://click-and-collect.linear-logic.org/?s=o&n=o%2C%21o%E2%8A%B8o&proof_transformation=1&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslSub4UdC6wcpw%2BxPIisUM%2FDU96uPUsSW4WGq29bgQWSkZuLsHQNlQSuJJY1%2Fwhv%2Bwj5PBMOfWTPqJjekJ%2F4AbjjPeEld4aqcgmDL6nhNhNMqIK3S%2BdlPrnNUKMTK1Vsa7N6%2BexEUxZNp%2FAVwmpL4geAqFsConAqyJfOE5zu2%2B7nywsFHyyrXVuNV0HZj%2BED0T7kEC6L0Owu72AvFoeqhBXyT1HUNQWuiC7%2FLOjs69F7KAEeB7yyCyqCB3KkOkoHg%2F77Q0PQtVk1%2Fp6GM4Vsp5WILhMteYda%2FeO3Fu1jXAEm8yn4nln1Vtre47leZYwWdvMxffOXicd%2FV3Z6Ir2mMUEliMouw89fZhQVI73bekOs2J2Fadx2bL5bO8cFzjBDfatvESOsPHXFRyCjlFJ6%2BVyrKdvWYalFpbDT8BPQDcwwpDGQd1CqReqgD06Jg%2FQxs8za3RrKLh9M7B4MIPpILwPdqlvNqkijRVvWFLnzx%2F%2BdjltaFb7qUOfuQMbv%2F1XBR9g%3D%3D)
  * [Y](https://click-and-collect.linear-logic.org/?s=o&n=o%2C!o%E2%8A%B8o&cut_mode=1&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslSub4UdC6wcpw%2BxPIisUM%2FDU96uPUsSW4WGq29bgUwwGLR5eRh%2BVD8DkMojLvBUaM6QT1Jmah2RSdgTk5pB3DOxBPjy61PwJv0%2B0wyl6st1gMFVaf5x1C68jfjbWYAU6LVh3%2B72VO%2B%2FEp2w2%2B8pPFgKT9W6OJ4J0CSrioyoJ6gVU9pgdhtD9Z6iGx6Ru5N8BtbHXcXIAOH8C2QE5IYBEMkmRsiCmxb6anQIb8OaoHVjeeR0MK87E3HO48Piuc6G86U8BckBcCdMmuf9qbHgXpGdb8CuWfmvOYzn32v%2F4gaHDVtPaBy4QjrSltgk5manustaDdxdI469MPa6JPa05pnbIVknY63bcjhJRx5guewY%2FoCiq2DBt6LfaJm5CQlibOT56twf%2BUWjG6cpLID413F1K2mw6kNIX7YkllwKIBNTYrDZm%2B3SaxVe7hxtFGMwsmIOErBFkcIKtfOQ3ocRHUIaRAyVy2tRK0ddtUJKOITevLDx3hEBJWRbBgCK0ghdwHgIf%2F%2FOX4iA%3D)
* [a with a ::= ?a^](http://click-and-collect.linear-logic.org/?s=a&n=a%2C%3Fa%5E)
  * [a](https://click-and-collect.linear-logic.org/?s=a&n=a%2C%3Fa%5E&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslQktcCz%2BD84j34wQAj9VRZZFy7CcHa3FjI81Oh6N9aUnqcy0XSjzd6Qt6Q4D273VPEJylfERGj9UutGDwiNto7PIzBaUwaAQrWqb3of6UHEN1NTjpw3zeSUqmqQcVgaEy1OGj8O467dEmOeT4EAhwOp31MtO0%2FhelmsAEsyPEgCTNuOigsjgtqJ464UN8v7orIpyO3yDW9HkaW1RMGygeaKcnZ2ZwlL%2F3hRmAQ%3D%3D)
  * [Ω](http://click-and-collect.linear-logic.org/?s=&n=a%2C%3Fa%5E&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajrUiKOKzW2grfalMe2OncQoTft6Ex%2BQJ9mLBZogq7j6hvb4IvmNar6Gxqzd01To%2BylQexdgI6DWAXMYC0lHyuT5%2B6V1qQIsAc0RTNN6P6n1ksMmvpbnf8wFUIv9nGgUwggZ2AdlAf6yEDNod%2BAhGNhKriTNnfjcF%2FZ%2FMXm0IDhsYSump1U0Fi9fEWZmF6a%2Ferpnw%2BDiI8xKKZW1T1qHdVsWnZGQJMm00N5899Y7Db1%2Fg8E%2FcUXcY%2Fu4Dx1cqka3Xhw9k%2B6LWUpz%2FqkdnoWEsoIieto%2B%2B%2FbW53i4%2FEibXPXVfHmoGNf%2B%2BAtZbA%3D%3D)
  * [Y](http://click-and-collect.linear-logic.org/?s=a&n=a%2C%3Fa%5E&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslQktcCz%2BD84j34wQAj9VRZZFy7CcHa3FjI81Oh6N9aUnqcy0XSjzd6Qt6Q4D273VPEJylfERGj9UutGDwiNto7PIzBaUwaAQrWqb3of6UHEN1NTjpw3zeSUqmqQcVgaEy1OGj8O49SEyq23F75hXbKEmSA7zpSI4QYvDNNZ8KCLb0Nuf0UZonW4ZNbJ76fNXZvqlf0hrO0TAfLVy8WXkG898zVfx2TaWaC9TuB8x2%2BQNGuPoPDc%2BmSFb1JY6g9oWZr7Fl9Y3%2Bj7pR0cHOrRqpi1c3hR%2FdwOdIJsweVxlVm7PA6h%2FrqUJ1fHj8D5vniPi9aSXETsgFzFKXnpzKfFiqBPxPebgs6L72Jmu%2BxIaK41v1ebYz8YugGU%2F%2F79DEsw%3D)
* [N with N ::= 1⊕N](https://click-and-collect.linear-logic.org/?s=N&n=N%2C1+%2B+N&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslN0vePncDNqmC0%2BGDWpnpdJtlyD1IGG43cIpy1uMsVkwyNI7DTKouiGkd6g9H11viGnDfm2TDlcWaFNJ%2FD8xNVF8QPplNQA%3D) (Peano natural numbers)
  * [0](https://click-and-collect.linear-logic.org/?s=N&n=N%2C1+%2B+N&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslN0vePncDNqmC0%2BGDWpnpdCAR6c9SAGSHm%2BINkWc8IfafrwTqc8V8eb49BHr9D2VBF1BL%2BKEgEsR74aISfi5GhXrx%2B7mGZcRYiJYCupWYlw83KzqipGhiEeiROHJ%2BStEzXcLcV4kuLw%2F49gRuF7%2F6s9iUJ2uddziAXb%2Fm0SMBLgS0FNtNv%2Fwu1Zy)
  * [1](https://click-and-collect.linear-logic.org/?s=N&n=N%2C1+%2B+N&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslN0vePncDNqmC0%2BGDWpnpdCAR6c9SAGSHm%2BINkWc8IfafrwTqc8V8eb49BHr9D2VBF1BL%2BKEgEsR74aISfi5GhXrx%2B7mGZcRYiJYCupWYlw83KzqipGhiEeiRIlJoJA7XAb77aeHP9DA%2Bp%2FVVD3PQu0nZHOHPFsL3JuGJbeUwhkgk8EIgWFVV6q4t4Df%2F9Yxl2U%3D)
  * [succ](https://click-and-collect.linear-logic.org/?s=N+%7C-+N&n=N%2C1+%2B+N&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl5TNc9IpsMO0FeJWvwtztFN7zEMV705PvS4SfvOXuX2m8v9zc4Dow2AbH7Ja6n%2Fm4fFMqaK%2BFoBfNRWjR0Q%2Bsv42%2BiT2XwCuWgWdaWTO1H%2FObc%2FCKxxCtgkcfXDNGgkrzYgJgR50p3dHjMIoFrQdNe6uX%2FqRFAgNZV1xeCwHoSTFMvWQ6abjwkTa3sTgcI%2BnU%2FPVoog3I874HO%2By%2F6txuoA%3D)
  * [pred](https://click-and-collect.linear-logic.org/?s=N+%7C-+N&n=N%2C1+%2B+N&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl5TNc9IpsMO0FeJWvwtztFN7zEMV705PvS4SfvOXuX2m8v9zc4Dow2AbH7Ja6n%2Fm4fFMqaK%2BFoBfNRWjczAOvrd2dR1ig%2FIEZHTH6oI1mSHk3ZvO1lSZegN33bQyVMXcMpLID%2B0hjhCLtFy0xuOlh07UUdfnGx0LWvl6d%2FjnxZv4qT%2BTVLKN%2FjCSEXnFNhvpoM7LbUUvxGCpgoALJYnZm6D9REy0wHLNev%2BLMc%2BSUytNEd6RyzaANvcQBNlLgfhITaCB3sJ7iMguw8Nk7f4s4NQ%3D)
  * [pred 1](https://click-and-collect.linear-logic.org/?s=N&n=N%2C1+%2B+N&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTslN0vePncDNqmC0%2BGDWpnpdCAR6c9SAGSHm%2BINkWc5Q3HIet8H7TEueaM45N9snzWuCvJsZ%2BYLrPBDXmBqb6lW2zqf2axPe0tOLZkDitMqnGW4sVociqK72RTRAbm2u%2FTeWUpM%2BBch%2FlxfLa%2BpKw7nvOwm9b%2BrSrbtO5lW3NjrHWv%2BCVQVYSHG4VaOq%2FlSbymQ%2B2F%2ByYdYf%2FQyXaKUKG0%2BObABAIi41HOel0%2Fqrn%2BwQ6G%2B7on5EVz7JjUyzu9zMUfboqCXmLb%2FsFk7H%2Btota9kmQy921PEUEQnHxsB9kd%2FzexwQA%3D)
