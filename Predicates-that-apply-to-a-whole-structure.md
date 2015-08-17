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
(type! :X (implies (comp odd? :a)) {:b [pos? even?}))
```

There are two parts above, the *antecedent* and the *consequent*. The antecedent is a predicate. When it is falsey, the consequent is ignored. As is common for structure-typing's predicates, a predicate that throws an exception is treated as false. So the above is a no-op if the value doesn't contain `:a`:

```clojure
example
```


