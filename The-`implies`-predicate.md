Normally, all [check-preds](https://github.com/marick/structural-typing/wiki/Glossary#check-preds) are evaluated. Consider this type:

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
user=> (type! :OddInt (preds/implies integer? odd?))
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

That notation makes a convenient way to say that two keys most both or neither be present:

```clojure
user=> (type! :X (pred/implies :x :y
                               :y :x))
```

Note that `implies` can take many `if-then` pairs. Since any type description can be described by a single map (a [canonical type description](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description)), that doesn't limit its power. It may be inconvenient, though. For that reason, you can use `all-of`:

```


The first predicate behaves like it would outside of `implies`, except that any exceptions it throws are turned into a `false` value:

```clojure
user=> (type! :X (preds/implies pos? odd?))
user=> (pos? "hi")
ClassCastException java.lang.String cannot be cast to java.lang.Number  clojure.lang.Numbers.isPos (Numbers.java:96)
user=> (built-like :X "hi")
=> "hi"
```

After all, `"hi"` is certainly not an positive number.

Although the then-part is, in this case, a predicate, it can be any single [condensed type description](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description). It happens that `odd?` is a condensed type that's shorthand for `{[] [odd?]}`: that is, it requires that the whole value given to `built-like` be odd or nil.

The following example makes the "type" of the then-part more clear:

```clojure
user=> (type! :X (preds/implies :x (requires :y :z)))
```

As is common in Clojure, the "predicate" in the if-part can be a keyword. For convenience, the then-part can also be abbreviated to a keyword when only one is required:

```clojure
user=> (type! :X (preds/implies :x :y))
```

That makes for a somewhat tolerable notation for requiring that two keywords both be present if either of them is:

```clojure
user=> (type! :X (preds/implies :x :y
                                :y :x))
```

That is, `implies` can take any number of if/then pairs. 

An unfortunate consequence: all other functions that take condensed type descriptions can take any number of them, but `implies` can take only one. If you want to say that the existence of `:x` implies that `:y` exists and is odd *and* `:z` exists and is even, you have to use `all-of`:

```clojure
user=> (type! :X (preds/implies :x (preds/all-of (requires :y :z) {:y odd?, :z even?})))
```

#### A gotcha

Other predicates in the `structural-type/preds` namespace are true Clojure predicates. For example, you can use `member` anywhere you want:

```clojure
user=> (map (preds/member [1 2 3]) [1 3 5])
(true true false)
```

That is not the case for `implies`:

```clojure
user=> ( (preds/implies odd? pos?) 3)
#object[clojure.lang.AFunction$1 0x1d280886 "clojure.lang.AFunction$1@1d280886"]
```

Next: [[Home]]