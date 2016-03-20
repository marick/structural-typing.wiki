In a [canonical type description](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description), maps are single-level with paths on the left and [checkers](https://github.com/marick/structural-typing/wiki/Glossary#checker) on the right:

```clojure
{[:location :x]  [integer?]
 [:location :y]  [integer?]
``` 

In [condensed type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description), though, you're allowed to put maps where checkers are normally found:

```clojure
(type! :X {:location {:x integer?
                      :y integer?}})
```

Some people prefer definitions that look like the structures they define. This behavior also supports building types by reference to earlier definitions, via `includes`:

```clojure
(type! :X {:location (includes :Point)})
```

`includes` works by looking up and substituting an existing type description.

Maps and checkers can be mixed:

```clojure
(type! :X {:location [required-path (includes :Point)]})
```