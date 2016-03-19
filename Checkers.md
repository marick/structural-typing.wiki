Checkers are functions that are applied to [[non-nil|the problem of nil] [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value). As usual, both `false` and `nil` return values count as a failure; all other values count as success. Any exception thrown is caught, and the check is considered `false`.

### Pseudocheckers

There are three tokens that *look* like predicates and appear with other checkers: `required-path`, `reject-missing`, and `reject-nil`:

```clojure
user=> (type! :X {:x [even? reject-missing]})
user=> (built-like :X {})
:x does not exist
=> nil
```

They are not actually predicates. They only appear in that position because it seemed better to lump them with predicates than to create a different syntax for them. They actually adjust how `built-like` traverses structures, rather than how [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value) are processed.
