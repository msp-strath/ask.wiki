# Data Types in [`ask`](Home)

The things that `ask` programs compute and that `ask` proofs are about are *data*. Which data exist? Those whose existence we declare! We have *inductive data types*, introduced using a notation pinched from Haskell, and a little reminiscent of *grammars*. For example, we might invent the natural numbers yb declaring
```haskell
data Nat = Z | S Nat
```
or, if we feel lush with vertical space,
```haskell
data Nat
  = Z
  | S Nat
```