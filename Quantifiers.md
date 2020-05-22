The language, as it stands, consists of typed expressions. The expressions can combine with one another if the input type of one expression matches up with the type of the other. For example, `runs: e -> t` can combine with `bill: e` to form the compound expression `runs(bill): t`.

The expressions are used by an agent to receive sensory input, to reason and plan, and to communicate with other agents. An agent has a _belief base_, the set of sentences they hold to be true. In addition, the agent follows rules of inference to derive other conclusions from its belief base. An example of such a rule is something like:

`M |- A, M |- B => M |- and(A, B)`

which states: if the mental state proves `A`, and the mental state proves `B`, then it proves `and(A, B)`. Another example of an inference rule is

`M |- dog(x) => M |- animal(x)`

which states: if x is a dog, then x is an animal. Suppose an agent had as a belief base `{dog(fido)}` an they were asked

`?(and(dog(fido), animal(fido)))`.

The agent would recursively apply inference rules until the premise was found in the belief base. By applying the conjunction rule and the dog-animal rule, the agent can answer the question affirmatively just from `dog(fido)`.

Inference rules allow the agent to reason about more sentences than they explicitly represent. However, the agent can't directly _say_ these rules to another agent, because they're not expressions of the language. If one agent wanted another agent to be able to reason from the fact that something's a dog to the fact that it's an animal, we'll need to supplement the language in some way.

In our languages, this is one of the reasons we have quantifiers like _all_, _most_, _some_, etc. For example, from the claim that _all dogs are animals_ we can conclude from the fact that _Fido is a dog_ that _Fido is an animal_.

If we want to add quantifiers to our language, it's not obvious how to do so. Quantifiers in natural language exhibit _quantifier scope ambiguity_, where sentences like _everyone loves someone_ could mean _there's someone such that everyone loves them_ (suppose it's Brittany Spears), or it could mean that, for each person, they love a possibly distinct person (suppose it's their spouse). We want to avoid this ambiguity in our language, if possible. Two solutions come to mind.

***
### Variable binding approach

The first is the approach taken in first-order logic. In first-order logic, quantifiers have variables which bind to occurrences of the variable within a formula. So, for example,

`Ax[dog(x)][animal(x)]`

might express _all dogs are mammals_ and

`Ex[dog(x)][barks(x)]`

might express _some dog barks_. The quantifier scope ambiguity is disambiguated, and both readings are captured by different expressions:

(Brittany Spears) `Ey[person(y)][Ax[person(x)][loves(x, y)]]`

(Spouse) `Ax[person(x)][Ey[person(y)][loves(x, y)]]`

Furthermore, an expression like _every bear cleans itself_ can be expressed as

`Ax[bear(x)][cleans(x, x)]`. 

***
### Combinator approach

Otherwise, there's a way to do it without variable binding like this `all(dog, animal)` or `some(dog, barks)` where the quantifier takes two predicates as arguments. The way to get subject-object quantification, then, is to use a type-lifting operator, `g`, on a quantifier phrase.

To understand type-lifting, consider it with the truth-function `not`, which takes a sentence and outputs one. `not(A)` is the negation of sentence `A`. But then, you can't yet say something like _everyone who doesn't run walks_, since the quantifier takes two predicates. So, we apply `g` to `not` and get an expression that takes a predicate and outputs a predicate (or, equivalent but less intuitively, it takes a predicate and an individual, and yields a truth-value). So, for example, `g(not, run, bill)` is equivalent to `not(run(bill))`. Now, we can express the quantified expression: `all(g(not, run), walk)`. With inference rules that capture the equivalence of _not_ expressions and lifted _not_ expressions, we can now reason about quantified expressions we couldn't before.

Same goes for subject-object quantification. We need to lift a quantifier phrase. So, for example, we'll have `some(person)` and apply `g` to it to get `g(some(person))`, which, instead of taking a predicate and yielding a truth value, now takes a 2-place relation and yields a predicate (or equivalently, takes a 2-place relation and individual and yields a truth-value). Next, we apply `loves` yielding

`g(some(person), loves): e -> t`.

Now, it's a predicate, which can combine with `all(person)` to yield

`all(person, g(some(person), loves))`.

From the order of application of inference rules, this is equivalent to the Brittany Spears reading. To derive the other reading, we simply apply `g` to the other quantifier phrase.

`some(person, g(all(person), converse(loves)))`

Notice, how I applied, `converse` in the second example. This is because the order in which arguments are applied to the relation changes as its scope precedence does, so we need to correct for the argument flip-flop with another combinator, `converse`, which applies to a relation, such that `converse(R, a, b)` holds just in case `R(b, a)` holds. (if three-place-relations or higher are introduced and we wish to quantify over each position, we'd need to have `shift` and `swap` operations to accomodate any argument arrangement).

These constructions are a little confusing, at first, but they get easier to deal with over time. If that isn't enough, though, one can provide shorthand that hides applications of the lift operator. We introduce `coord` such that `coord(R, P, Q)` holds just in case `P(g(Q, R))` does. So the two readings then become

(Brittany Spears) `coord(loves, some(person), all(person))`

(Spouse) `coord(converse(loves), all(person), some(person))`

Furthermore an `itself` operator can be introduced to express the bear sentence from above:

`all(bear, itself(wash))`

***
### Discussion

The combinator approach took a bit more explanation, but it's all possible within the syntax of the language as it stands now. To accommodate the variable approach, we'd have to introduce sub-types to the language, which isn't computationally infeasible, but would lead to overhauling the visual design of the language, since the way type-compatibility is expressed is by color compatibility. Sub-typing would mean that some expressions accept a super-type like `e` while some only accept individual variables `e*`. But that would mean they'd have different colors, and then the super-type color wouldn't visually match the border color of all expressions it's supposed to accept.

Additionally, it's unclear how easy it is for players to learn the variable approach versus the combinator approach; variables are more intuitive for those experienced with math or logic but maybe not for everyone who'd be playing the game. Furthermore, more words can be introduced to hide the structural complexity of lifted expressions, such as was indicated with the `coord` operator. It's an open question what makes the most sense to people. It may make sense to playtest each approach when the details are worked out.