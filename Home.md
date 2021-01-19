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

> *&#x3008;method&#x3009;* ::= `?` | `by` *&#x3008;rule&#x3009;* | `from` *&#x3008;proposition&#x3009;* | `given`

The `?` method indicates a *stub*: you are being asked to choose a more convincing method. Otherwise you can invoke a proof rule (using the keyword `by`), or you can unpack the reason for something that is proven (using the keyword `from`), or you can choose to record that what you are being asked to prove is `given` as a hypothesis. By design, `ask` allows you to omit proofs by the `given` method, as they are regarded as sufficiently obvious.

Meanwhile, subproofs are quite like proofs, but they might have extra hypotheses, introduced by keyword `given`

> *&#x3008;subproof&#x3009;* ::= *&#x3008;proof&#x3009;* | `given` *&#x3008;propositions&#x3009;* *&#x3008;proof&#x3009;* <br/>
> *&#x3008;propositions&#x3009;* ::= *&#x3008;proposition&#x3009;* | *&#x3008;proposition&#x3009;* `,` *&#x3008;propositions&#x3009;*

But what about propositions and rules?

## Propositions and Rules

Let me show you them in (soon to be implemented) `ask` syntax. The `prop` keyword introduces a new propositional connective by giving a template for the way you write it, with each parameter position showing the parameter *type*. `Prop` is the *type* of propositions. Then, in a `where` clause, we specify the *introduction* rules, exactly by giving a *typical example* of how to use them in a proof. Names which start with a lowercase letter (when not keywords) are *schematic variables* standing for anything of the right type. By contrast, Identifiers which begin in Uppercase (e.g., `ImpI`) are *constructors* which make things, not variables which stand for things. 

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

We have two base cases. There are propositions `False` (which cannot be proven) and `True` (which can be proven with no subgoals).

    prop False

    prop True where
      prove True by TrueI

Whenever a subgoal is `True` or introduces `False` as a hypothesis, `ask` considers it trivial and does not demand a proof.

We could use `-> False` as logical negation, but to respect the way negation and implication are independently valid notions, we take

    prop Not p where
      prove Not p by NotI where
        given p prove False

which in turn allows us to add classical `Contradiction`

    prove p by Contradiction where
      given Not p prove False

We thought about demanding `prove Not (Not p)` but that leaves no choice but to invoke `NotI`, so we saved you a step.

## Interactive Proof

Let's work through out example proof a step at a time. We start with a top-level stub
```
prove p & q -> q & p ?
```
We have no hypotheses and our goal is an implication (because `&` has higher precedence than `->`). So we need to prove an implication, and that's what the rule `ImpI` is for. We replace the stub method `?` with the more progressive method `by ImpI` and send
```
prove p & q -> q & p by ImpI
```
Faced with this, `ask` matches the goal and the rule `ImpI` with the available rules and finds that, yes, you can `prove a -> b by ImpI`, if you substitute `a = p & q` and `b = q & p`, and that yields subgoal `given p & q prove q & p`, which gets returned as a stub
```
prove p & q -> q & p by ImpI where
  given p & q prove q & p ?
```
We now have one hypothesis, so we may choose either to analyse that hypothesis or proceed with the goal. Let's bash on with the latter. We send
```
prove p & q -> q & p by ImpI where
  given p & q prove q & p by AndI
```
and that matches the `AndI` rule, so back comes
```
prove p & q -> q & p by ImpI where
  given p & q prove q & p by AndI where
    prove q ?
    prove p ?
```
Each of those subgoals follows from the hypothesis, so we may send
```
prove p & q -> q & p by ImpI where
  given p & q prove q & p by AndI where
    prove q from p & q
    prove p from p & q
```
and `ask` is happy. Why? Well, for `prove q from p & q`, `ask` wants, firstly, to check that `p & q` even holds. It's given as a hypothesis, so no need to say anything. Next it unpacks the reason for `p & q`: it must have come from `AndI` with subproofs of `p` and `q`, so now we face `given p, q prove q` but that is also obvious by appeal to hypothesis. The same happens for `p`. If you want to spell out all the appeals to hypotheses, you can:
```
prove p & q -> q & p by ImpI where
  given p & q prove q & p by AndI where
    prove q from p & q where
      prove p & q given
      given p, q prove q given
    prove p from p & q where
      prove p & q given
      given p, q prove p given
```
will also be accepted.

Meanwhile, consider the road not taken. We could have said
```
prove p & q -> q & p by ImpI where
  given p & q prove q & p from p & q
```
and despite the fact that our goal is neither `p` nor `q`, `ask` makes progress, breaking down `p & q` into two separate hypotheses `p` and `q`
```
prove p & q -> q & p by ImpI where
  given p & q prove q & p from p & q where
    given p, q prove q & p ?
```
so now when we say
```
prove p & q -> q & p by ImpI where
  given p & q prove q & p from p & q where
    given p, q prove q & p by AndI
```
the two generated subgoals follow without further comment. We can still say
```
prove p & q -> q & p by ImpI where
  given p & q prove q & p from p & q where
    given p, q prove q & p by AndI
      prove q given
      prove p given
```
if we want. Note that the hypotheses available are those which are `given` on the path through the proof from the top to the particular subproof we're working on. As you work on subproofs within subproofs, more hypotheses may be given, but no hypothesis is forgotten.