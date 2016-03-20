Structures may contain extra parts. For example, a type description that defines only keys `:a` and `:b` will accept a structure that also contains `:c`.

### Rationale

Consider this example:

```clojure
(type! :AB (requires :a :b)
           {:a integer?, :b integer?})

(-> (built-like :AB {:a 10, :b 2})
    step1
    step2)
```

Let's say the pipeline converts its input into a derived structure with a key `:ab` that's calculated from `:a` and `:b`. Perhaps the resulting structure looks like this:

```clojure
{:a 10, :b 2, :ab 22}
```

Now, what should happen if there's an extra key, like `:c`? If the pipeline was built with Clojure functions like `update`, `assoc`, and `dissoc`, that key-value will "go along for the ride" and be included in the output:

```clojure
{:a 10, :b 2, :ab 22, :c "vanishing point"}
```

That's perfectly appropriate in the vast number of cases: such a pipeline is usually "about" a substructure and has nothing to say about what, if anything, is in the rest of the original structure. Therefore ignoring extra substructures is this library's default.

### What to do about it (if you want something different)

If the default is inappropriate in your case, or if you just generally object to it, use the [exactly-keys](http://marick.github.io/structural-typing/structural-typing.preds.html#var-exactly-keys) checker. The `:AB` type could be augmented by applying `exactly-keys` to the [[whole value|Checking the Whole Value]]:

```clojure
(require '[structural-typing.preds :as preds])
(type! :AB (preds/exactly-keys :a :b)
           {:a integer?, :b integer?})
```

Note that, unlike `requires`, `exactly-keys` only allows keys (keywords or integers), not paths. If you want to restrict a deeply-nested substructure, you apply `exactly-keys` to the path to it. In the following, we want the substructure at `[:user :name]` to have only two keys:

```clojure
(type! :X {[:user :name] [(preds/exactly-keys :naming-tradition :parts)]})
```

`exactly-keys` has a variant named [at-most-keys](http://marick.github.io/structural-typing/structural-typing.preds.html#var-at-most-keys) that is used the same way:

```clojure
(type! :X {[:user :name] [(preds/at-most-keys :naming-tradition :parts)]})
```

But whereas `exactly-keys` will cause a type failure if the substructure were missing, say, `:naming-tradition`, `at-most-keys` will not. Both will complain if there's an extraneous value at `[:user :name]`, such as `:nickname`.