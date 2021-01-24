# Syntax of [`ask`](Home) Proofs

Let's be more precise about the syntax of proofs.

> *&#x3008;proof&#x3009;* ::= *&#x3008;head&#x3009;* | *&#x3008;head&#x3009;* `where` *&#x3008;subproofs&#x3009;*

A proof has a head, and it might have a `where` clause with subproofs. We say `where` is a "layout herald", meaning that it announces the arrival of a block of stuff, indented consistently and strictly more than the head. You can split the head over multiple lines as long as the later lines are indented more than the first: we know it's still the head until the `where` shows up.

> *&#x3008;subproofs&#x3009;* ::= | *&#x3008;indent&#x3009;* *&#x3008;subproof&#x3009;* *&#x3008;subproofs&#x3009;*

The block of subproofs is either empty or it has at least one subproof. It's a bit tricky to give a formal grammar for consistent indentation, but I mean enough whitespace to get you to the same indented column each time.

> *&#x3008;head&#x3009;* ::= `prove` *&#x3008;proposition&#x3009;* *&#x3008;method&#x3009;*

Meanwhile, the head of a proof is the keyword `prove` followed by the goal (the proposition to prove) and the method (how to prove it). There are currently four available methods.

> *&#x3008;method&#x3009;* ::= `?` | `by` *&#x3008;rule&#x3009;* | `from` *&#x3008;proposition&#x3009;* | `given`

The `?` method indicates a *stub*: you are being asked to choose a more convincing method. Otherwise you can invoke a proof rule (using the keyword `by`), or you can unpack the reason for something that is proven (using the keyword `from`), or you can choose to record that what you are being asked to prove is `given` as a hypothesis. By design, `ask` allows you to omit proofs by the `given` method, as they are regarded as sufficiently obvious.

Meanwhile, subproofs are quite like proofs, but they might have extra hypotheses, introduced by keyword `given`

> *&#x3008;subproof&#x3009;* ::= *&#x3008;proof&#x3009;* | `given` *&#x3008;propositions&#x3009;* *&#x3008;proof&#x3009;* <br/>
> *&#x3008;propositions&#x3009;* ::= *&#x3008;proposition&#x3009;* | *&#x3008;proposition&#x3009;* `,` *&#x3008;propositions&#x3009;*
