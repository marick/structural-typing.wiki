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

It can also be used in the interior of a path, though I tend use its synonym `through-each` for that. The following claims that a `:figure` substructure has both `:fill` and `:line` fields. Each of them has a `:color`, which must be an `rgb-string?`

```clojure
(type! :X {[:figure (through-each :fill :line) :color] rgb-string?})
```

Another function, [paths-of](http://marick.github.io/structural-typing/structural-typing.type.html#var-paths-of), is convenient when you want to take a type with optional substructures and require all of them. Here, for example, is how to convert an `:InputFigure` into a `:CompletedFigure`:

```clojure
(type! :InputFigure 
       {[:lines ALL (each-of :start :end)]       (includes :Point)
        (each-of :line-color :background-color)  rgb-string?})

(type! :CompletedFigure (includes :InputFigure)
                        (requires (paths-of :InputFigure)))
```

*Note*: 0.14.0 introduces [requires-mentioned-paths](http://marick.github.io/structural-typing/structural-typing.type.html#var-requires-mentioned-paths), which can be used to do the same thing:

```clojure
(type! :CompletedFigure (requires-mentioned-paths (includes :InputFigure)))
```

It's not clear that leaves any role for `paths-of`.

Next: [[Paths implied by maps on the right hand side|Paths from maps on the right hand side]]