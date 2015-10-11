In a map, you'll often have several keys that have the same type (or, equivalently, the same [check-preds](https://github.com/marick/structural-typing/wiki/Glossary#check-preds)). It's a bit annoying to repeat them:

```clojure
(type! :Point {:x integer?
               :y integer?})
```

You can instead use [each-of](http://marick.github.io/structural-typing/structural-typing.type.html#var-each-of):

```clojure
(type! :Point {(each-of :x :y) integer?})
```

`each-of` can also be used within a path:

```clojure 
(type! :Figure {[:points ALL (each-of :x :y)] integer?})
```

It can also be used in the interior of a path, though I tend use its synonym `through-each` for that. The following claims that a `:Figure` has both `:fill` and `:line` fields. Each of them has a `:color`, which must be an `rgb-color?`

```clojure
(type! :Figure {[(through-each :fill :line) :color] rgb-string?})
```
