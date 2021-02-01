This feature is not yet implemented, but I'm hoping that trying to write the documentation will help me design it.

Equations are written *lhs* `=` *rhs*, and they live in type `Prop`.

Now because `ask` supports *constructor overloading* &mdash; a symbol may be a constructor of more than one type &mdash; it's not terribly helpful to write an equation between two constructor-headed terms. If you can (and you indeed can) avoid writing such equations, then `ask` will infer the type from one side and check the type of the other. Be assured that `ask` knows that constructors are injective and disjoint, so the only way that *C s1 ... sn* `=` *D t1 ... tm* can ever be true is if *D* is *C*, *m* is *n* and *si* = *ti* for *i* in 1 .. *n*.

Meanwhile, `ask` also has *functions*, so we admit
```
prove (=)@(s -> t) f g by FunExt where
  given x :: s prove f x = g x
```
not to mention propositions themselves, so we have
```
prove (=)@Prop p q by Equiv where
  given p prove q
  given q prove p
```

I'm using `@` as the manual override for arguments usually left implicit. It's not unusual to write equivalences between constructor-headed propositions, so we take `(<=>) = (=)@Prop` to spare our blushes.

A further key rule is
```
prove p as q where
  prove q
  prove p = q
```

More to follow...