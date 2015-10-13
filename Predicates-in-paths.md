A predicate may appear in a path expression:

```clojure
(type! :X {[:a pos?] even?})
```

To match `:X`, positive values of `:a` must be even:

```clojure
user=> (built-like :X {:a 1})
[:a pos?] should be `even?`; it is `1`
=> nil
```

However, non-positive values needn't be:

```clojure
user=> (built-like :X {:a -1})
=> {:a -1}
```

Note that predicates within paths differ from right-hand side predicates in that they are neither protected from `nil` values nor are exceptions turned into `false`:

```clojure
user=> (built-like :X {:a "string"})
[:a pos?] is not a path into `{:a "string"}`
nil
```

If you want to allow any value for `:a`, you can use the [implies](http://marick.github.io/structural-typing/structural-typing.preds.html#var-implies) predicate:

```clojure
user=> (type! :X {:a (preds/implies pos? even?)})
user=> (built-like :X {:a 1})
=> {:a 2}
user=> (built-like :X {:a 1})
:a should be `even?`; it is `1`
=> nil
user=> (built-like :X {:a "string"})
=> {:a "string"}
```

It's typical to use predicates in paths to filter out values selected by `ALL`. The following, for example, checks only the maps in a collection for an even `:a` value:

```clojure
user=> (type! :X {[ALL map? :a] even?})
user=> (built-like :X [1 {:a 2} "quux" {:a 1} {:a 3} 3])
[3 map? :a] should be `even?`; it is `1`
[4 map? :a] should be `even?`; it is `3`
=> nil
```

Next: [[Error cases]]