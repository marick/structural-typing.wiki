`requires` is shorthand for using `required-path` on the right-hand side of maps.

```clojure
(type! :X (requires :a :b))  ; same as:
(type! :X {:a required-path
           :b required-path})
```

Note that `requires` can take any path, not just isolated keywords:

```clojure
user=> (type! :X (requires [ALL :b :c]))
user=> (built-like :X [{} {:b 1} {:b {}} {:b {:c nil}}])
[0 :b] does not exist
[1 :b :c] encountered `1` when a map or record was expected
[2 :b :c] does not exist
[3 :b :c] has a `nil` value
=> nil
```

If you want to describe ...


