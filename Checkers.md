*Updated to 2.0. That adds literals, since 1.0 only had functions.*

Checkers may be functions or literals. Functions are applied to [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value). Most literals are checked against leaf values with `=`. Some types of literals, most notably regular expressions, are handled specially. That special handling can be skipped by using the `exactly` checker: `(exactly #"foo")`.

In all cases, two events are special:

* Any exception thrown is caught, and the check is considered `false`:

* Checkers are never applied to `nil`. (See [[the problem of nil]].)

### Functions

As usual, both `false` and `nil` return values count as a failure; all other values count as success.

### Pseudocheckers

There are three tokens that *look* like predicates and can appear with other checkers: `required-path`, `reject-missing`, and `reject-nil`:

```clojure
user=> (type! :X {:x [even? reject-missing]})
user=> (built-like :X {})
:x does not exist
=> nil
```

They are not actually predicates. They only appear in that position because it seemed better to lump them with predicates than to create a different syntax for them. They actually adjust how `built-like` traverses structures, rather than how [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value) are processed.

### Literals - the special cases

A **regular expression** checks for a match using `re-find`. (That is, matches are partial.)

```clojure
user=> (built-like {:a #"a+b"} {:a "Thaaaaabat"})
=> {:a "Thaaaaabat"}
user=> (built-like {:a #"a+b"} {:a "Thaaaaaat"})
:a should match #"a+b"; it is "Thaaaaaat"
=> nil
```
