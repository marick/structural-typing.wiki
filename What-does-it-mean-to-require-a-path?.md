The meaning of paths like `[:a ALL :b ALL :c]` is supposed to be unsurprising. If you're ever surprised, this may help.

Suppose you have this type:

```clojure
(type! :Path {[:a :b :c] required-key})
```

Because there must be a path to the `:c` key, it's an error for any key in the path to be missing:

```clojure
user=> (checked :Path {:a 1})
[:a :b :c] must exist and be non-nil
=> nil
user=> (checked :Path {:a {:b 1}})
[:a :b :c] must exist and be non-nil
=> nil
```

When paths include descriptions of vectors, it's still the case that every key must be present when the vectors are not empty:

```clojure
(type! :Path2 {[:a ALL :b ALL :c] required-key})

user=> (checked :Path2 {:a [{:b 1}]})
[:a ALL :b ALL :c] is not a path into `{:a [{:b 1}]}`
=> nil

user=> (checked :Path2 {:a [{:b [{:Z 1}]}]})
[:a ALL :b ALL :c] must exist and be non-nil
=> nil
```

However, there's a slight wrinkle. While a key that precedes `ALL` may **not** be omitted:

```clojure
user=> (checked :Path2 {})
:a must exist and be non-nil
=> nil
```

... it's valid for an intermediate array to be empty, because `ALL` includes "none":

```clojure
user=> (checked :Path2 {:a []})
=> {:a []}
user=> (checked :Path2 {:a [{:b []}]})
=> {:a [{:b []}]}

```

So read `(type! :Path2 {[:a ALL :b ALL :c] required-key})` this way:

1. There must be an `:a` key.
2. It is OK for `:a` to map to an empty collection.
3. If the collection is non-empty, each element must be a map with a `:b` key.
4. It is OK for [:a :b] to map to an empty collection.
5. If the collection is non-empty, each element must be a map with a `:c`key.



