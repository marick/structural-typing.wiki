Consider this condensed type description:

```clojure
(type! :X {:a required-path
           :b required-path})
```

It's surprising how often that's all the type checking you need. But that's rather a lot of typing. Therefore, it can be condensed with `requires`:

```clojure
(type! :X (requires :a :b))
```

Note that `requires` can be combined with other type descriptions that mention the same paths. This:

```clojure
(type! :X (requires :a :b) {:a even?, :b odd?)
```

... is the same as this:

```clojure
(type! :X {:a [required-path even?]
           :b required-path odd?]})
```

I rather like separating out the description of which paths are required from the predicates each must satisfy if present.

If you're programming in a style where each stage in a pipeline adds new structure, you could have one type that checks what's there, and another that checks that, in addition, everything has been added. That can be done like this:

```clojure
(type! :InProgress {:a even?, :b odd?})
(type! :Finished (requires :a :b) (includes :InProgress))
```

About `requires-mentioned-paths`?






NOTE: use of :x shorthand. Is this too stupid to live?