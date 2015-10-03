Consider the difference between these two type declarations:

```clojure
user=> (type! :X  {[ALL ALL] [             even?]})
user=> (type! :RX {[ALL ALL] [required-key even?]})
```

It seems reasonable for the first to allow a [[truncated collection|error cases]] like `[    ]`. But what about the second? Does it allow `[    ]`? Or is a doubly-nested structure required - like, at least, `[ [] ]`?

I'm inclined to think the latter. However, the code does allow `[   ]`. Preventing that would require more rethinking and rework than I'm willing to do right now. 

The general rule is this. Suppose you have any path with an `ANY` or `RANGE` (I'll use `ANY` for clarity):

```clojure
[... ANY ...]
```

Processing occurs from left to right. When the `ANY` is encountered and the remainder of the structure is an empty collection (or `nil`), nothing further is done. As a result, the right-hand side predicate list is *not checked at all*, so the `required-key` argument cannot have an effect.
