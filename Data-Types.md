# Data Types in [`ask`](Home)

The things that `ask` programs compute and that `ask` proofs are about are *data*. Which data exist? Those whose existence we declare! We have *inductive data types*, introduced using a notation pinched from Haskell, and a little reminiscent of *grammars*. For example, we might invent the natural numbers by declaring
```haskell
data Nat = Z | S Nat
```
or, if we feel lush with vertical space,
```haskell
data Nat
  = Z
  | S Nat
```
Where grammars have *productions*, data types have *constructors*: `Z` and `S` are the constructors of `Nat`. Here, we are saying that `Nat` is a type of data, then after the `=` we say what type of data it is, by giving templates for the different ways you can make its values, separated by `|` which you can read as "or", even though it is just syntax here, not a logical connective. While grammar productions can freely mix terminal and nonterminal symbols, data types are more reassuringly predictable. Each template begins with a constructor, i.e. an identifier beginning with a capital letter, and is followed by zero or more placeholders for the payload data which that constructor brings. The simplest way to give such a placeholder is just to write the type of value expected in that place.

So what we are saying here is that `Nat` is a `Type`, and that every value in `Nat` is built in one of two ways. Either it is `Z`, or it is `S` *n*, where
*n* is also a value in `Nat`. That is, natural numbers start from nothing and are made by counting. Indeed, we not merely permit but encourage you to name things in `data` declarations. You can and should write
```
data Nat
  = Z
  | S (n :: Nat)
```
where the `::` means "has type".

