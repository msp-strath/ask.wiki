# `ask`

Still very much under construction, `ask` is a proof assistant designed to assist in the teaching of logic to beginners. Its syntax is based on the Haskell programming language, using nested indentation to indicate tree structure, and many of the same layout and identifier conventions, so it may help Haskell beginners, too. At the moment, it can handle propositional logic, but watch this space...

To use `ask`, you feed in a partial proof, and out comes a new version of that proof which is at least as good, and hopefully better. You `ask`, and the machine collaborates with you on your proof document. It fills in missing subgoals, and I'm afraid to say, it comments out things it can't understand or doesn't see the point of. (Error reporting is terse, just now, but will improve.) Subgoals which need input from you are left as *stubs*, marked with `?`. When your proof has no stubs and `ask` can't see any way to make it better, returning your input unchanged, that means it agrees with your proof and you've completed it!

## Example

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

## Grammar

Let's be more precise about the syntax of proofs.

> *&#x3008;proof&#x3009;* ::= *&#x3008;head&#x3009;* | *&#x3008;head&#x3009;* `where` *&#x3008;subproofs&#x3009;*

A proof has a head, and it might have a `where` clause with subproofs. We say `where` is a "layout herald", meaning that it announces the arrival of a block of stuff, indented consistently and strictly more than the head. You can split the head over multiple lines as long as the later lines are indented more than the first: we know it's still the head until the `where` shows up.

> *&#x3008;subproofs&#x3009;* ::= | *&#x3008;indent&#x3009;* *&#x3008;subproof&#x3009;* *&#x3008;subproofs&#x3009;*

The block of subproofs is either empty or it has at least one subproof. It's a bit tricky to give a formal grammar for consistent indentation, but I mean enough whitespace to get you to the same indented column each time.

> *&#x3008;head&#x3009;* ::= `prove` *&#x3008;proposition&#x3009;* *&#x3008;method&#x3009;*

Meanwhile, the head of a proof is the keyword `prove` followed by the goal (the proposition to prove) and the method (how to prove it). There are currently three available methods.

> *&#x3008;method&#x3009;* ::= `?` | `by` *&#x3008;rule&#x3009;* | `from` *&#x3008;proposition&#x3009;*

The `?` method indicates a *stub*: you are being asked to choose a more convincing method. Otherwise you can invoke a proof rule (using the keyword `by`), or you can exploit something you know (using the keyword `from`).

Meanwhile, subproofs are quite like proofs, but they might have extra hypotheses, introduced by keyword `given`

> *&#x3008;subproof&#x3009;* ::= *&#x3008;proof&#x3009;* | `given` *&#x3008;propositions&#x3009;* *&#x3008;proof&#x3009;* <br/>
> *&#x3008;propositions&#x3009;* ::= *&#x3008;proposition&#x3009;* | *&#x3008;proposition&#x3009;* `,` *&#x3008;propositions&#x3009;*

But what about propositions and rules? Let me show you them in (soon to be implemented) `ask` syntax. The `prop` keyword introduces a new propositional connective by giving a template for the way you write it, with each parameter position showing the parameter *type*. `Prop` is the *type* of propositions. Then, in a `where` clause, we specify the *introduction* rules, exactly by giving a *typical example* of how to use them in a proof. Names which start with a lowercase letter (when not keywords) are *schematic variables* standing for anything of the right type. By contrast, Identifiers which begin in Uppercase (e.g., `ImpI`) are *constructors* which make things, not variables which stand for things. 

    prop Prop -> Prop where
      prove a -> b by ImpI where
        given a prove b
    infixr 1 ->

So, "implies" (written `->`) joins two propositions, and you prove `a -> b` by showing that given `a`, `b` follows. The `infixr 1` means that `->` has low precedence and nests to the right, i.e. `a -> b -> c` means `a -> (b -> c)`, and `(a -> b) -> c` really needs those parentheses.

    prop Prop & Prop where
      prove a & b by AndI where
        prove a
        prove b
    infixr 7 &

To prove `a` "and" `b`, prove `a` and prove `b`! Again, `&` nests rightward but has higher precedence than `->`, so `a & b -> c` means `(a & b) -> c`.

Meanwhile, there is a choice of ways to prove an "or":

    prop Prop | Prop where
      prove a | b by OrIL where
        prove a
      prove a | b by OrIR where
        prove b
    infixr 6 |

Note that `|` also nests to the right, and its precedence level is between that of `->` and that of `&`.

Lastly, we have two base cases. There are propositions `False` (which cannot be proven) and `True` (which can be proven with no subgoals).

    prop False

    prop True where
      prove True by True

Note that `True` is both the name of the proposition and the name of the rule which proves it.