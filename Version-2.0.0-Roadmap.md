### Protocols

Expose new protocols to permit more control and expressivity.

* `ICssSelector`
* `ICssDeclaration`
* `ICssRule`
* `ICssAtRule`
* `ICssUnit`

#### Rational

The current compiler relies solely on extending types with the `garden.compiler.IExpandable` and `garden.compiler.ICSSRenderer` as well as builtin datatypes. Because of this library consumers are effectively locked into Garden's small set of types and interpretation of Clojure data structures. A great example of this can be seen in a line from [`garden.compiler/expand-rule`](https://github.com/noprompt/garden/blob/master/src/cljx/garden/compiler.cljx#L268) which says

```clj
(let [[selector children] (split-with (complement coll?) rule)
  ...)
```

This works but what we really should say is

```clj
(let [[selector children] (split-with selector? rule)
  ...)
```

where `selector?` simply means `(satisfies? garden.protocols.ICssSelector x)`. The difference is subtle but leaves the door open for others to answer that question. Suppose we wanted to use the [Enlive style selector syntax](https://github.com/cgrand/enlive#selector-syntax). We cannot do this now but by implementing `ICssSelector` for `IPersistentVector`, etc. we could. Further, the idea of what constitutes CSS is hardcoded all over the compiler. Why should a map be interpreted as declaration any more than a custom data type? Or a vector a rule? It seems too strict.
