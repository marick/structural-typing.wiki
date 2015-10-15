If a [check-pred](https://github.com/marick/structural-typing/wiki/Glossary#check-preds) has a name (is the value of a Var), that name is used in error messages:

```clojure
[:location :y] should be `integer?`; it is `:z`
```

Anonymous functions are, by default, printed unhelpfully:

```clojure
user=> (type! :Short #(< (count %) 5))
user=> (built-like :Short "ljkkdjkdjdkj")
Value should be `<custom-predicate>`; it is `"ljkkdjkdjdkj"`
=> nil
```

One easy way to see a better name is to take advantage of the fact that `fn` allows a name between it and the body:

```clojure
user=> (type! :Short (fn short [x] (< (count x) 5)))
user=> (built-like :Short "ljkkdjkdjdkj")
Value should be `short`; it is `"ljkkdjkdjdkj"`
=> nil
```

Another way is just to assign the function to a Var. Note that you don't have to use `defn`:

```clojure
user=> (def short? #(< (count %) 5))
user=> (type! :Short short?)
user=> (built-like :Short "ljkkdjkdjdkj")
Value should be `short?`; it is `"ljkkdjkdjdkj"`
=> nil
```

A final way is to use the `show-as` function:

```clojure
user=> (type! :Short (show-as "short" #(< (count %) 5)))
user=> (built-like :Short "ljkkdjkdjdkj")
Value should be `short`; it is `"ljkkdjkdjdkj"`
=> nil
```

Next: [[Defining your own helpful predicates]]