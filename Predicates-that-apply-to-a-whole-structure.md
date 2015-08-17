A predicate that stands alone is assumed to apply to the whole structure:

```clojure
(type! :String string?)
(checked :String 1)
more
```

In fully-expanded form, such predicates are considered to have an empty path. The above is the same as:

```clojure
(type! :String {[] [string?]})
```

Such predicates can be combined with other descriptions. The following type describes a map that must have an even number of key-value pairs, one of which - `:b` - must be a string.

```clojure
(type! :Odd map? (->> (comp even? count) "even size")
            {:b [required-key string?]})
```

Whole-type predicates are often used to express relationships between keys. The `implies` predicate can be useful there. The following says that if `:a` is odd, `:b` must be a positive even number:

```clojure
(use 'structural-typing.preds)
(type! :X (implies (comp odd? :a)) {:b [pos? even?}))
..examples..
```

There are two parts above, the *antecedent* and the *consequent*. The antecedent is a predicate. When it is falsey, the consequent is ignored. As is common for structure-typing's predicates, a predicate that throws an exception is treated as false. So the above is a no-op if the value doesn't contain `:a`:

```clojure
example
```

The antecedent supports the idiom of using a keyword as a function. The following requires that `:b` be odd if `:a` exists:

```clojure
(type! :X (implies :a {:b odd?}))
```

The antecedent can be anything that can appear in a [[condensed type description|All about condensed type descriptions]]. In the following, the existence of `:a` implies that `:b`, `:c`, and `:d` all exist:

```clojure
(type! :X (implies :a [:b :c :d]))
```

Here, if `:sidecar?` is (exactly) true, `:sidecar` must be a `:Point`:

```clojure
(type! :Point [:x :y])
(type! :S (implies (comp true? :sidecar) {:sidecar (includes :Point)}))
```

The antecedent is a single form. If you want to combine multiple forms, use `all-of`. Its arguments can be any number of condensed type descriptions:

```clojure
(type! :S (implies :b (all-of [:c :d :e]
                              {:f even?}
                              (comp even? count))))
```

The above is equivalent to:

```clojure
(type! :S (implies :b {[:c] [required-key]
                       [:d] [required-key]
                       [:e] [required-key]
                       [:f] [even?]
                       []   [(comp even? count)]}))
```

