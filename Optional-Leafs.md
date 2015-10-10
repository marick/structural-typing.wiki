## A first possibly-surprising fact

**Keys are optional unless they are specifically required**

Given this type:

```clojure
(type! :Point {:x integer? :x integer?})
```

... the input structure need contain neither `:x` nor `:y`. But if either is present, it *must* be an integer.

### Rationale

Processing pipelines often have the job of taking an an incomplete structure and completing it by adding new substructures. (For example, one step in a pipeline might reach out to a database to get the map corresponding to an id, then `merge` that value into the original structure.) That given, you could either:

1. require all the substructures mentioned in the type definition, but add a way to mark them as optional, or
2. make all substructures optional, but add a way to mark them as required.

I chose the second, if only to make type descriptions be additive, like the processing pipelines they support.

### What to do about it.

1. The predicate `required-path` can be added to the right-hand side of a path/predicates pair:

    ```clojure
    (type! :Point {:x [required-path integer?]
                   :y [required-path integer?]})
    ```

2. That can be wordy, so you explicitly name the required paths with `requires`:

    ```clojure
    (type! :Point (requires :x :y)
                  {:x integer? :y integer?})
    ```

3. If you object to my choice between the two options, and you want every substructure you mention to be required, wrap the condensed type descriptions in `requires-mentioned-paths`:

    ```clojure
    (type :Point (requires-mentioned-paths {:x integer? :y integer?}))
    ```

One note on `requires-mentioned-paths`: you have to mention a path for it to be required. What if a `:Point` should have a `:color` key, but you have nothing else to say about it (have no checking predicates like `string?` to apply)? The easiest way to mention `:color` is `requires`:

    ```clojure
    (type :Point (requires-mentioned-paths (requires :color) 
                                           {:x integer? :y integer?}))
    ```

It does no harm to be **very emphatic** that `:color` is required (by stating it twice).


## The second fact

**Structures may contain extra parts**. For example, a type description that defines only keys `:a` and `:b` will accept a structure that also contains `:c`.

### Rationale

Consider this example:

```clojure
(type! :X (requires :a :b)
          {:a integer?, :b integer?})

(-> (built-like :X {:a 10, :b 2})
    step1
    step2)
```

The pipeline converts its input into a derived structure with a key `:ab` that's calculated from `:a` and `:b`. It also deletes those keys, since they're no longer needed. Perhaps the resulting structure looks like this:

```clojure
{:ab 22}
```

Now, what should happen if there's an extra key, like `:c`? If the pipeline was built with Clojure functions like `update`, `assoc`, and `dissoc`, that key-value will "go along for the ride" and be included in the output:

```clojure
{:ab 22, :c "vanishing point"}
```

That's perfectly appropriate in the vast number of cases: such a pipeline is usually "about" a substructure and has no nothing to say about what, if anything, is in the rest of the original structure. Therefore ignoring extra substructures is the default.

### What to do about it

If the default is inappropriate in your case, or if you just generally object to it, use [exactly-keys](http://marick.github.io/structural-typing/structural-typing.preds.html#var-exactly-keys). In the above example, we can say that `:a` and `:b` are required and nothing else is allowed like this:

```clojure
(require '[structural-typing.preds :as preds])
(type! :X (preds/exactly-keys :a :b)
          {:a integer?, :b integer?})
```

Note that, unlike `requires`, `exactly-keys` only allows keys (keywords or integers), not paths. If you want to restrict a subpath, you use `exactly-keys` on the right-hand side of a path/predicates pair:

```clojure
(type! :X {:name [(preds/exactly-keys :naming-tradition :parts)]})
```

If you want a subset of the keys you care about to be missing, but consider extra keys an error, use [at-most-keys](http://marick.github.io/structural-typing/structural-typing.preds.html#var-at-most-keys).



