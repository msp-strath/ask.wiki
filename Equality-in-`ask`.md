This feature is not yet implemented, but I'm hoping that trying to write the documentation will help me design it.

Equations are written *lhs* `=` *rhs*, and they live in type `Prop`.

Now because `ask` supports *constructor overloading* &mdash; a symbol may be a constructor of more than one type &mdash; it's not terribly helpful to write an equation between two constructor-headed terms. If you can (and you indeed can) avoid writing such equations, then `ask` will infer the type from one side and check the type of the other. Be assured that `ask` knows that constructors are injective and disjoint, so the only way that *C s1 ... sn* `=` *D t1 ... tm* can ever be true is if *D* is *C*, *m* is *n* and *si* = *ti* for *i* in 1 .. *n*. 