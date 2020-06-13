Demonstrative expressions like _this_ or _that cat_ use context to determine their referent. So, saying something like _that cat is gray_ will be true when you're pointing to a gray cat, and false when you're pointing to a white one.

As it stands, the language uses a special demonstrative expression `that ~> ref` where `ref` is a direct reference to a game object. So, an expression like `tree(that ~> #4251)` says that some object in the world is a tree.

This isn't a workable solution, however. Because the expression directly refers to a game object, an agent can 'know' something it shouldn't. Suppose an agent had the sentence `at(the(table), that ~> #9182)` in their belief base, where the game object is a kettle. The agent doesn't know the kettle was moved, and assumes it's still at the table. Suppose the agent wants to go to the kettle: if it has a reference to the game object, it'll go directly to the transform of the game object. The agent should go to the table, but instead they go directly to the new location of the kettle.

So, directly referring expressions need to be replaced. What with? We don't want an agent to have to explicitly name every object they come across. However, using just `this` or `this tree` wouldn't individuate what it needs to in the mental state. Sometimes, two uses of the word `this` refer to different things, and sometimes the same, depending on the context. Because a sentence in the belief base persists over time, context would change without any change to the syntax of the sentence. This would lead to a sentence, which is supposed to represent one and the same belief, instead changes its content over time as a function of changing context.

Instead, these one-off names should be handled by parameters, individual names that are generated on-the-fly. A simple way to do so is to assign an ID value and increment it as parameters are needed. When one agent wants to speak to another agent about an object, they'll have to use descriptions and demonstrative expressions/gestures to make sure they are coordinating; they can't assume they both are using the same parameter.

As an immediate result of this, the language of thought diverges in an important way from public language, because

1. some mental symbols are not shared between all agents
2. sentences in the mental state can't rely on context, but public-language expressions can, and often must, rely on context.

This means that, when choosing what to say, the translation between mental and public language is more involved. Speech is a kind of action, and when there's a one-to-one connection between mental and spoken language, an agent can apply simple transformations from their goal and the sentence to utter. So, for example, if the goal is `believes(bill, red(clifford))` then the sentence that should be uttered is simply `assert(bill, red(clifford))`. When the goal is something like `believes(bill, red(#23#))`, things get trickier. There should be an inference rule, something along the lines of:

`M |- attends_to(x, y, t); M |- says(self, assert(F(that)), t) => M |- believes(x, F(y))`

This states, if x is paying attention to an object, y, and I say `assert(F(that))` to x, then x will come to believe `F(y)` (using their own mental symbol to refer to `y`).

The same rule, with some modification, can be used to interpret indexical sentences spoken by other agents. For example, let's say

`M |- says(x, assert(F(self)), t) => M |- believes(x, F(x))`

and so on.