It is recommended to start with the [C1ick ⅋ c⊗LLec⊥ tutorial](https://click-and-collect.linear-logic.org/#tutorial) first.

_Not all sequents below are provable!_

# Multiplicative Connectives
1. [⊢ A<sup>⊥</sup>⅋A](https://click-and-collect.linear-logic.org/?s=A%5E%7CA)
2. [⊢ A, B<sup>⊥</sup>⊗A<sup>⊥</sup>, B](https://click-and-collect.linear-logic.org/?s=A%2C+B%5E*A%5E%2C+B)
3. [A⊗B ⊢ B⊗A](https://click-and-collect.linear-logic.org/?s=A*B+%7C-+B*A)
4. [⊢ A⊗A<sup>⊥</sup>, B, B<sup>⊥</sup>](https://click-and-collect.linear-logic.org/?s=A*A%5E%2C+B%2C+B%5E)
5. [⊢ (A⊗A)⅋(A<sup>⊥</sup>⅋A<sup>⊥</sup>)](https://click-and-collect.linear-logic.org/?s=%28A*A%29%7C%28A%5E%7CA%5E%29)
6. [⊢ (A<sup>⊥</sup>⊗A)⅋(A<sup>⊥</sup>⅋A)](https://click-and-collect.linear-logic.org/?s=%28A%5E*A%29%7C%28A%5E%7CA%29)
7. [A ⊢ A⊗A](https://click-and-collect.linear-logic.org/?s=A+%7C-+A*A)
8. [A⊗A ⊢ A](https://click-and-collect.linear-logic.org/?s=A*A+%7C-+A)
9. [(A⅋A<sup>⊥</sup>)⊗(A⅋A<sup>⊥</sup>) ⊢ A⅋A<sup>⊥</sup>](https://click-and-collect.linear-logic.org/?s=%28A%7CA%5E%29*%28A%7CA%5E%29+%7C-+A%7CA%5E)
10. [⊢ A<sup>⊥</sup>⅋B, B<sup>⊥</sup>⊗C, C<sup>⊥</sup>⊗D, A⊗D<sup>⊥</sup>](https://click-and-collect.linear-logic.org/?s=A%5E%7CB%2C+B%5E*C%2C+C%5E*D%2C+A*D%5E)

# Multiplicative Units
11. [⊢ 1, ⊥](https://click-and-collect.linear-logic.org/?s=1%2C+_)
12. [A⊗1 ⊢ A](https://click-and-collect.linear-logic.org/?s=A*1+%7C-+A)
13. [A ⊢ ⊥⊗A](https://click-and-collect.linear-logic.org/?s=A+%7C-+_*A)
14. [⊢ 1, A<sup>⊥</sup>⊗A](https://click-and-collect.linear-logic.org/?s=1%2C+A%5E*A)
15. [⊢ (1⅋1)⊗⊥](https://click-and-collect.linear-logic.org/?s=%281%7C1%29*_)
16. [⊢ A<sup>⊥</sup>⅋B, B<sup>⊥</sup>⅋A, ⊥⊗⊥](https://click-and-collect.linear-logic.org/?s=%E2%8A%A2+A%5E%7CB%2C+B%5E%7CA%2C+_*_)
17. [⊢ A⊗(B<sup>⊥</sup>⅋C), (A<sup>⊥</sup>⅋B)⅋(⊥⊗C<sup>⊥</sup>)](https://click-and-collect.linear-logic.org/?s=A*%28B%5E%7CC%29%2C+%28A%5E%7CB%29%7C%28_*C%5E%29)

# Additive Connectives
18. [A ⊢ A&amp;A](https://click-and-collect.linear-logic.org/?s=A+%7C-+A%26A)
19. [A ⊢ A⊕A](https://click-and-collect.linear-logic.org/?s=A+%7C-+A%2BA)
20. [A⊕B ⊢ B⊕A](https://click-and-collect.linear-logic.org/?s=A%2BB+%7C-+B%2BA)
21. [⊢ A<sup>⊥</sup>⊕A](https://click-and-collect.linear-logic.org/?s=A%5E%2BA)

# Multiplicative and Additive Connectives
22. [A&amp;B ⊢ A⊗B](https://click-and-collect.linear-logic.org/?s=A%26B+%7C-+A*B)
23. [A&amp;B, A&amp;B ⊢ A⊗B](https://click-and-collect.linear-logic.org/?s=A%26B%2C+A%26B+%7C-+A*B)
24. [(A⊗B)&amp;(A⊗C) ⊢ A⊗(B&amp;C)](https://click-and-collect.linear-logic.org/?s=%28A*B%29%26%28A*C%29+%7C-+A*%28B%26C%29)
25. [(A⊗B)⊕(A⊗C) ⊢ A⊗(B⊕C)](https://click-and-collect.linear-logic.org/?s=%28A*B%29%2B%28A*C%29+%7C-+A*%28B%2BC%29)
26. [(A&amp;1)⊗(B&amp;1) ⊢ A&amp;B](https://click-and-collect.linear-logic.org/?s=%28A%261%29*%28B%261%29+%7C-+A%26B)
27. [⊢ (1⊕A<sup>⊥</sup>)&amp;(A<sup>⊥</sup>⅋B), A⊗(B<sup>⊥</sup>⅋(⊥⊕B))](https://click-and-collect.linear-logic.org/?s=%281%2BA%5E%29%26%28A%5E%7CB%29%2C+A*%28B%5E%7C%28_%2BB%29%29)

# Additive Units
28. [⊢ 1⊕⊤](https://click-and-collect.linear-logic.org/?s=1%2BT)
29. [⊢ (A<sup>⊥</sup>⅋B)⊗⊤, A⊗⊤](https://click-and-collect.linear-logic.org/?s=%28A%5E%7CB%29*T%2C+A*T)
30. [⊢ ((((⊤⅋1)⊗⊥)⅋0)⊗⊤)⅋1](https://click-and-collect.linear-logic.org/?s=%28%28%28%28T%7C1%29*_%29%7C0%29*T%29%7C1)

# Exponential Connectives
31. [⊢ ?A⅋1](https://click-and-collect.linear-logic.org/?s=%3FA%7C1)
32. [1 ⊢ !?1](https://click-and-collect.linear-logic.org/?s=1+%7C-+%21%3F1)
33. [?A ⊢ !A](https://click-and-collect.linear-logic.org/?s=%3FA+%7C-+%21A)
34. [!A ⊢ !A⊗!A](https://click-and-collect.linear-logic.org/?s=%21A+%7C-+%21A*%21A)
35. [?!A ⊢ ?!?!A](https://click-and-collect.linear-logic.org/?s=%3F%21A+%7C-+%3F%21%3F%21A)
36. [⊢ 1⅋!?⊥, ?1⊗?1](https://click-and-collect.linear-logic.org/?s=%7C-+1%7C%21%3F_%2C+%3F1*%3F1)
37. [⊢ (1⅋1)⊗⊥, ?(?1⊗?1)](https://click-and-collect.linear-logic.org/?s=%7C-+%281%7C1%29*_%2C+%3F%28%3F1*%3F1%29)
38. [!A⊗!B ⊢ !(A⊗B)](https://click-and-collect.linear-logic.org/?s=%21A*%21B+%7C-+%21%28A*B%29)
39. [?(!A⊕!B) ⊢ ?!(A⊕B)](https://click-and-collect.linear-logic.org/?s=%3F%28%21A%2B%21B%29+%7C-+%3F%21%28A%2BB%29)
40. [!?!A⊗!?!B ⊢ !?!(A⊗B)](https://click-and-collect.linear-logic.org/?s=%21%3F%21A*%21%3F%21B+%7C-+%21%3F%21%28A*B%29)
41. [⊢ (?0⅋1)⊗(⊥⅋!⊤)](https://click-and-collect.linear-logic.org/?s=%28%3F0%7C1%29*%28_%7C%21T%29)
42. [!A⊗!B ⊢ !(A&B)](https://click-and-collect.linear-logic.org/?s=%21A*%21B+%7C-+%21%28A%26B%29)
43. [?A⅋?B ⊢ ?(A⊕B)](https://click-and-collect.linear-logic.org/?s=%3FA%7C%3FB+%7C-+%3F%28A%2BB%29)

# Cut Elimination

## Key cases

* [⊗/⅋](https://click-and-collect.linear-logic.org/?s=%E2%8A%A2+%CE%93%2C+%CE%94%2C+%CE%A3&proofTransformation=1&p=XQAAgAD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwA9iIoHZADSvL4AO2WnajJ4cSZ3uOM1Jm1oajsTKyplYJRzl9eyXig67oHQyYTsldG6YZbhW3kJVBZ46aBAM2u0WKhYWylk9Da8HJ7I3QRShhMy92zt6XL8T%2Fuszls%2BLW8DU4noleVb%2BUJnE6XbwlM1g81llaHLbBQHt64XslrMPSy4y%2BZ%2B6puOkcrcEWl0%2BjL3%2BTDlbdIcJA5FTq%2BhodYGY%2F7%2Bd0DmM5Jdkm%2FXktSq6HYSdhN7UaB20C2IRB63gmyq1ZZOtMtjmMPG2qYwtwaeicU5vM6Pp0RVmR3uBFGhcs1kVhgH29ErJjTb74fMRp9br6ZK5kQnF9ahrwlm5xi5kOPXHUHxRValYVMx%2FSpFQANYDXgKueJAvUEFhwz%2FUjzDAA%3D%3D)
