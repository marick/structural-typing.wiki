## The first possibly-surprising fact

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










(preds/exactly-keys :name-strings :part-count))

Here's a possible 



. It adds a key `:ab` that's derived from the value of `:a` and `:b` and also removes both `:a` and `:b`. Should it be an error when this pipeline is given a map with value `:c`? I think, by default, the answer should be "no", so that's the default for this library.




Consider this type definition:

```clojure
(type! :Patient 
       {:name  (includes :Name)
        :next-appointment date-string?
                          ...})
```

Here are two perhaps-surprising facts:

1. Suppose that the definition of `:Name` does *not* include an `:honorific` field but the input data does. That is *not* an error: extra fields are ignored.

2. The structure need not contain a `:next-appointment` key. If it *is* present, though, `date-string?` must be true of it.

These two rules support **inexact data**:

**Primus:** Suppose a pipeline processes hashmaps containing keys `:a` and `:b`. It adds a key `:ab` that's derived from the value of `:a` and `:b` and also removes both `:a` and `:b`. Should it be an error when this pipeline is given a map with value `:c`? I think, by default, the answer should be "no", so that's the default for this library.

If you don't like this behavior, you can define a type that insists on exactly and only one set of keys:

```
(type! :Name
       {[:name-strings ALL] string?
        :name-strings       [sequential? not-empty?]
        :part-count         integer?
        ...}
       (preds/exactly-keys :name-strings :part-count))             ; <<===
```

See also [[at-most-keys FIX LINK|link]]. It allows keys to be missing, but disallows extra keys.



**Secundus**: What if the purpose of the pipeline is, among other things, to add keys 

