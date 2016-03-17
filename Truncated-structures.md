*Updated to 2.0. 1.X handled truncated structures much more crudely.*

As noted in the [README](https://github.com/marick/structural-typing#the-justification-of-some-seemingly-odd-design-choices), a big part of the motivation for this library is helping with the gradual building-up of complex structures. As such, its default behavior is to be tolerant when a type description's path descends into nothingness. Here's an example:

```clojure
user=> (built-like {[:a :b] even?} 
                   {:a {}})
=> {:a {}}
```

The default interpretation is that the `:b` branch of the structure hasn't been attached yet, so it'd be inappropriate to complain that the nonexistent value isn't even. Checkers ignore missing values.

However, this behavior can be overridden by adding `reject-missing` or `required-path` to the checkers on the right-hand side:

```clojure
user=> (built-like {[:a :b] [reject-missing even?]} 
                   {:a {}})
[:a :b] does not exist
=> nil
```

The rest of this page describes what it means for values to be missing. Note that `nil` can be handled several ways, as is described in [[the problem of nil]].

* **Keywords** and **strings** can be missing from maps or records

    By default, missing keys are accepted:
    ```clojure
    (built-like {:a even?} {})
    (built-like {"a" even?} {})
    ```
    
    `reject-missing` can produce errors for those cases:

    ```clojure
    user=> (built-like {:a [reject-missing even?]} {})
    :a does not exist
    => nil
    ```

* For **ALL**, missing elements are never an issue.

* **RANGE** and **integers** can have missing elements when indexes are out of range.

    By default, the missing elements are ignored

    ```clojure
    user=> (built-like {[(RANGE 0 30000)] even?} 
                       [1 2])
    [0] should be `even?`; it is `1`
    => nil

    user=> (built-like {[88] even?} 
                       [1 2])
    [1 2]
    ```

    ... but errors are produced with `reject-missing`:

    ```clojure
    user=> (built-like {[(RANGE 0 300)] [reject-missing even?]} 
                       [1 2])
    [0] should be `even?`; it is `1`
    [100] does not exist
    [101] does not exist
    [102] does not exist
    ...
    [10] does not exist     ;; the sorting is not great here...
    ...
    ```

* There's no way to present a **predicate** with a missing value.
