## Background
We're trying to talk about preferences, desires, value, utility, etc.

These notions are only fully definable over partitions. So, you can define a preference ordering over a mutually exclusive and exhaustive set of outcomes.

But, for us, the domain of preferences includes all possible outcomes. That means we'd have to define our preference ordering over the set of all possible worlds. (We can think of a possible world as a maximally specific state description) This is infeasible/maybe impossible!

So, we need a way of handling inclusive preferences, preferences/values/desires defined for propositions that contain more than one possible world. Consequently, the propositions can't always be exclusive.

The idea is simple: preferences are only fully coherent when they're defined over possible worlds. Similarly, they're _more coherent_ when they're _more specific_. So, for example, having preferences defined for _it being sunny and having sunscreen_ versus _it being cloudy and having sunscreen_ is better than using the preferences defined for _it being sunny_ versus _it being cloudy_ and _having sunscreen_ versus _not having sunscreen_. Prefer more specific preferences/values over more general ones when both are defined.

Specificity can be defined in terms of semantic strength. In the context of Entale, this has to do with entailment relations within the mental state.

Define _equivalence_ as follows:
    P ~ Q in M iff P entails Q in M and Q entails P in M.

Define _proximate entailment_ as follows:
    A ||- B in M iff A |- B in M and there is no C !~ B in M s.t. A |- C in M and C |- B in M.

Suppose, in the mental state M, A proximately entails B1, A proximately entails B2, ..., A proximately entails Bn. We want to determine the value for A. If value is defined for A, then we simply use it. If not, we sum the value defined for all Bi, that is, the set of all propositions proximately entailed by A.

This value determination is recursive, so the values for all Bi will sum all Ci proximately entailed by Bi, etc. If there is no value defined for any proposition entailed by A, then the value contribution of A is presumed to be nil [neutral(A), (A ~ neutral), value(A) = 0].

What this procedure does is determine the most specific set of propositions that 'covers' the proposition A, and sums them up. This is the best approximation of the value of A. That is: summing values (given perhaps a lexical/transfinite understanding of the sum) makes sense if the propositions found in the cover are value-independent; that is, the value of the one proposition doesn't affect the value of the other. The assumption of independence is supported by the fact that we didn't find a more specific proposition with value defined; the conjunction A & B should be value-defined if A and B were known to be value-dependent. Since A & B entails A and A & B entails B, it would have shown up earlier in the value-determination if it was defined. The assumption of value-neutrality of propositions whose value is not defined for any of its entailments is supported by similar reasoning; if it was known to be value-relevant, it should be somewhere defined.

The determination procedure is defined for conjunction as a kind of subset-combinatoric problem. A conjunction A & B proximately entails its immediate conjuncts. If A or B happens to be a conjunction as well, A & B will entail each of _its_ conjuncts too, etc. However those entailments technically aren't proximate by the earlier definition. We have to add one more rule to our notion of proximate entailment:

    A proximately entails B if A proximately entails B* and B is equivalent to B*.

This rule means we have to look out for logical equivalence in our recursive valuation procedure. That will involve applying different strategies for different sentence forms. I'll sketch out one with conjunction now.

If you treat each conjunct of a big conjunction (A & B & C & D ...) as an element of a set of propositions S = {A, B, C, ...}, then you can find the set of subsets S_0 for which the ^S_0 is value-defined, and no superset SS > S_0 is s.t. ^SS is value-defined. This is implemented in FindMostSpecificConjunction() and is used in DecideCurrentPlan() to get the best value-covering for the conjunction of all resolutions made in a plan.

It's harder to figure out how to solve for the general relation of entailment A |- B. Currently, the mental state M proves a sentence S by recursively backtracking through what could prove S via entailment. But it's not possible (at least right now) to get all (proximate) entailments of A.

Assuming we _did_ have such a search implemented though, it could be used to find the value of A. Simply ask, what is the value of A? If it is defined, you're done. Return it. If not, recur on the proximate entailments of A, call them A'i. The value of A is the sum of the values of A'i (which are each determined by recursively applying this same procedure).

How can we get the _other_ direction to work, too?

### Potential solution
Abandon the 'sorting' approach to knowledge claims, etc. and pursue _links_ instead. Links explicitly represent not only the strongest known information regarding Q (which may be some other proposition/sentence P). Put _Q_ in the knowledge base too, and _link_ them to the P that entails it.

So, e.g. when Susy tells you at(cat, mat), you put in K = knows(at(cat, mat), Susy) as well as at(cat, mat) with a link to K. If Sam also tells you at(cat, mat), then you should link at(cat, mat) to knows(at(cat, mat), Sam) as well. These are the _backward_ links, links to what _entails_ a given sentence. Not all sentences need to link what entails them; only sentences which would require inferences that are premise-expansive. e.g. rules whose conclusions apply to their own premises.

For value determination, we would need _forward_ links as well. These would include sentences like or(A, B), because its introduction rule is conclusion-expansive.

Proof search would then hop through links in addition to its normal recursive search. On adding a sentence, the links would need to be established as needed. Facing a contradiction and removing A means removing all sentences linked to A as well.

Are all links proximate?

If they are, they can be used in the value-determination procedure.
If they aren't, could they be marked as proximate?

### Problem 2: Lexical preferences and other conundrums

We want to say the u(A & B) = u(A) + u(B) when the value of A & B is not explicitly defined. However, we also want to define '+' in a way that allows explicitly defined preferences to supercede those of the assumed preferences. So, for example, if 0 < A < B < C, we want B < A & B < C. (At least a priori)

How to handle? Transfinite ordinal addition?

omega(P) and very(P)

to compare the value:
lexical, omegas first, then verys second

to sum the value:

`(o', v') = (o1, v1) + (o2, v2)`
`o' = {`
    `o1, if |o1| >= |o2|`
    `o2, if |o1| <  |o2|`
`}`

`v' = v1 + v2`



`A |- -> link or(A, B)`

`very(some(F, G)) |- some(F, G)`
`some(F, G) |/- some(F, G)`

`very(P) <- link |- P`

`and(A, B) <- link |- A`
`and(A, B) <- link |- B`

`if(A, B) <- link, A |- B`

`A, B |- and(A, B)`

`knows(P, x) |- P`

`M |/- a = b => M |- a != b`

`M |- A`
`M, A |- B`

`bad(A)`
`good(B)`

if A entails B in M then the value of A should count instead of the value of B.

### Temporary solution
Start the initial value at 0, not 1, so that only the resolutions for a plan are counted toward value. This allows precedence to supercede.

### Long-term solution
Need to have some way of getting all of what's entailed by some sentence A. (i.e. for a given M, what are all B s.t. M, A |- B). Order them in terms of entailment. The highest sentences in the rank with value defined, sum them, get your overall value.

### Idea
Instead of returning the proof BASIS, return fully structured proof. Then, you just ripple up the proof tree, and find the deepest value-defined lemma for all children of a node. That becomes the value at a given node.

The value at the root is the value for a given sentence A in a mental state M.
