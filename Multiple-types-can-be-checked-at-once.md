The most common use of `built-like` is with a single type name:

```clojure
user=> (built-like :Point {:x 1})
```

You can also use two or more types by enclosing them in a vector:

```clojure
user=> (built-like [:Colorful :Point] {:x 1})
```

You can also augment a type on the fly by adding any number of [condensed type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description) to the vector:

```clojure
user=> (built-like [:Point {:x odd?}] {:x 2})
```

Next: [[Checking structure without naming types]]