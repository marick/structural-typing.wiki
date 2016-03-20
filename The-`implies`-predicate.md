Normally, all [checkers](https://github.com/marick/structural-typing/wiki/Glossary#checker) are evaluated. Consider this type:

```clojure
user=> (type! :Odd integer? odd?)
```

The fact that a value is not an integer doesn't prevent the `odd?` predicate from being checked:

```clojure
user=> (built-like :Odd "foo")
Value should be `integer?`; it is `"foo"`
Value should be `odd?`; it is `"foo"`
=> nil
```

That's usually appropriate (I assert). But if you want to check that the value is odd *only if* it's an integer, you can use the [`implies`](http://marick.github.io/structural-typing/structural-typing.preds.html#var-implies) predicate:


```clojure
user=> (require '[structural-typing.preds :as pred])
user=> (type! :OddInt (pred/implies integer? odd?))
```

As with logical implication, if the first predicate is false, the second is irrelevant.

```clojure
user=> (built-like :OddInt "hi")
"hi"
```
Otherwise, the second is checked:

```clojure
user=> (built-like :OddInt 3)
3
user=> (built-like :OddInt 4)
Value should be `odd?`; it is `4`
nil
```

#### `implies` arguments are condensed type descriptions

Both the `if-part` and `then-part` of an `implies` can be any single [condensed type description](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description). Here is how you can check whether a map's `:y` value is odd when the `:x` value is an integer:

```clojure
user=> (type! :X (pred/implies {:x integer?} {:y odd?}))
user=> (built-like :X {})
{}
user=> (built-like :X {:x 1 :y 3})
{:x 1, :y 3}
user=> (built-like :X {:x 1 :y 4})
:y should be `odd?`; it is `4`
nil
```

Here is how you can say that `:y` is required whenever `:x` is:

```clojure
user=> (type! :X (pred/implies (requires :x) (requires :y)))
```

Alternately, as shorthand:

```clojure
user=> (type! :X (pred/implies :x :y))
```

That notation allows a convenient way to say that two keys most both or neither be present:

```clojure
user=> (type! :X (pred/implies :x :y
                               :y :x))
```

Note that `implies` can take many `if-then` pairs. The second of the pair is a *single* condensed type description. That differs from the rest of the library, where you can usually give many.

Since any type description can be described by a single map (a [canonical type description](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description)), this restriction doesn't *really* limit `implies`. It may be inconvenient, though. For that reason, you can use `all-of`:

```clojure
user=> (type! :X (pred/implies :point
                               (pred/all-of {:point (includes :Point)}
                                            (requires [:point :color]))))
user=> (built-like :X {:point 1 :color 2})
[:point :color] encountered `1` when a map or record was expected
[:point :x] encountered `1` when a map or record was expected
[:point :y] encountered `1` when a map or record was expected
=> nil
```
#### A gotcha

Other predicates in the `structural-type/preds` namespace are true Clojure predicates. For example, you can use `member` anywhere you want:

```clojure
user=> (map (pred/member [1 2 3]) [1 3 5])
(true true false)
```

That is not the case for `implies`:

```clojure
user=> ( (pred/implies odd? pos?) 3)
#object[clojure.lang.AFunction$1 0x1d280886 "clojure.lang.AFunction$1@1d280886"]
```
