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

The rest of this page describes what it means for values to be missing.

