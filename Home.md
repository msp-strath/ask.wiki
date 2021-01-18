# `ask`

Still very much under construction, `ask` is a proof assistant designed to assist in the teaching of logic to beginners. Its syntax is based on the Haskell programming language, using nested indentation to indicate tree structure, and many of the same layout and identifier conventions, so it may help Haskell beginners, too. At the moment, it can handle propositional logic, but watch this space...

To use `ask`, you feed in a partial proof, and out comes a new version of that proof which is at least as good, and hopefully better. You `ask`, and the machine collaborates with you on your proof document. It fills in missing subgoals, and I'm afraid to say, it comments out things it can't understand or doesn't see the point of. (Error reporting is terse, just now, but will improve.) Subgoals which need input from you are left as *stubs*, marked with `?`. When your proof has no stubs and `ask` can't see any way to make it better, returning your input unchanged, that means it agrees with your proof and you've completed it!

Here's a typical completed proof

    prove p & q -> q & p by ImpI where
      given p & q prove q & p by AndI where
        prove q from p & q
        prove p from p & q

Before getting into the detail, notice its *shape*:

    blah blah blah where
      rhubarb rhubarb
      rhubarb rhubarb

Each proof has a *head* at the top, then `where`, then an indented block of zero or more subproofs. (If there are no subproofs, you may skip the `where`.) Each subproof must be indented by at least one space (two is recommended) and all subproofs from the same head must be indented the same amount.