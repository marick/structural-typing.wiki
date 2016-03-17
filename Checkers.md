Checkers may be functions or literals. Functions are applied to [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value). Most literals are checked against leaf values with `=`. Some types of literals, most notably regular expressions, are handled specially. That special handling can be skipped by using the `exactly` checker: `(exactly #"foo")`.

In all cases, two events are special:

* Any exception thrown is caught, and the check is considered `false`:

* Checkers are never applied to `nil`. (See [[the problem of nil]].)

### Functions

As usual, both `false` and `nil` return values count as a failure; all other values count as success.

### Pseudocheckers

### Literals - the special cases

A **regular expression** checks for a match using `re-find`. (That is, matches are partial.)

```clojure
user=> (built-like {:a #"a+b"} {:a "Thaaaaabat"})
=> {:a "Thaaaaabat"}
user=> (built-like {:a #"a+b"} {:a "Thaaaaaat"})
:a should match #"a+b"; it is "Thaaaaaat"
=> nil
```
