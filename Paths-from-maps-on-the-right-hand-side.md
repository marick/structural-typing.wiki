In a [canonical type description](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description), maps are single-level with paths on the left and [check-preds](https://github.com/marick/structural-typing/wiki/Glossary#check-preds) on the right:

```clojure
{[:location :x]  [integer?]
 [:location :y]  [integer?]
``` 

In [condensed type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description), though, you're allowed to put maps where predicates are normally found:

```clojure
(type! :X {:location {:x integer?
                      :y integer?}})
```

This can also be done indirectly via `includes`:

```clojure
(type! :X {:location (includes :Point)})
```

Maps and predicates can be mixed:

```clojure
(type! :X {:location [required-path (includes :Point)]})
```

Next: [[Predicates in paths]]