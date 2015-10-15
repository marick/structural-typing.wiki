As noted [[earlier|Multiple types can be checked at once]], you can include free-standing [condensed type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description) in a call to `built-like`:

```clojure
user=> (built-like [:Point {:x odd?}] {:x 2})
```

You can take a step further and not use a type name at all:

```clojure
user=> (built-like [{:x odd?} {:y even?}] {:x 2})
```

If there's only one condensed type description, you don't need the vector:

```clojure
user=> (built-like {:x odd?} {:x 2})
:x should be `odd?`; it is `2`
=> nil
```

Next: [[Checking the whole value]]
