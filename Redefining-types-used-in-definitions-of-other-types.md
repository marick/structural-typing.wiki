[Condensed type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description) are "compiled" into [canonical descriptions](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description) before being stored in a [type-repo](https://github.com/marick/structural-typing/wiki/Glossary#type-repo).

Condensed type descriptions contain *no* references to other types. Consider two definitions of an `:Arrow` type. The first builds on top of `:Point`:

```clojure
user=> (type! :Point (requires :x :y))
user=> (type! :Arrow {(each-of :head :tail) (includes :Point)})
```

The second doesn't use `:Point`:

```clojure
user=> (type! :Arrow {(each-of :head :tail) {:x required-path, :y required-path}})
```

Those two definitions result in the *identical* canonical type description.

Suppose you used the first version, the one that builds on `:Point`. A possible gotcha: if you now redefine `:Point`, that change has **no effect** on `:Arrow`. 

So: put all groups of related types in the same namespace. And reload it when you change any type.
