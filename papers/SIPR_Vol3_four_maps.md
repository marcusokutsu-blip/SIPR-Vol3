# Four maps

The faces of one zero, in order (ρ, ρ̄, 1−ρ, 1−ρ̄), are permuted by the Klein group.

| map | action | permutation |
| --- | --- | --- |
| id | s ↦ s | (0, 1, 2, 3) |
| C | s ↦ s̄ | (1, 0, 3, 2) |
| τ | s ↦ 1 − s | (2, 3, 0, 1) |
| τC | s ↦ 1 − s̄ | (3, 2, 1, 0) |

Each square is the identity. They commute. The set is closed: the product of any two is one of the four. There is no fifth map in this group.

On Re s = 1/2, ρ coincides with 1 − ρ̄ and ρ̄ coincides with 1 − ρ, so the four geometric points collapse to two. Off the line they separate by 2w in the real direction.

This is a fact about the functional equation and Schwarz reflection. It is not Bombieri’s sentence. The sentence is the claim that the collapsed case is the only one that occurs.

The Lean file `SIPR_Vol3_FourMaps.lean` checks the involutions, the commute, and the closure. It does not mention P(T).

Bombieri’s record — the clock the ledger is read against — sits outside this group. Calling it a fifth face contradicts the closure just stated.
