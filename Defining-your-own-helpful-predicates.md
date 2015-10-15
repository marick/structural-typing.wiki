You can use any-simple predicate as-is, no need to define it specially:

```clojure
user=> (def short? #(< (count %) 12))
user=> (built-like [string? short?] "1234567890123")
Value should be `short?`; it is `"1234567890123"`
=> nil
```

If, however, you want to define a function that generates a predicate, and you want good error messages, you need to do a little extra work. Consider the predefined [`member`](http://marick.github.io/structural-typing/structural-typing.preds.html#var-member) predicate. A simple way of defining it would be this:

```clojure
user=> (defn member [coll]
         (fn [value]
           (boolean ((set coll) value))))
user=> (built-like (member [1 2 3]) 4)
Value should be `<custom-predicate>`; it is `4`
=> nil
```

The problem with it is the `<custom-predicate>`. You'd rather see this:

```clojure
user=> (built-like (preds/member [1 2 3]) 4)
Value should be a member of `[1 2 3]`; it is `4`
nil
```

Defining a user-friendly predicate-creating function requires two things:

1. Giving the created predicate a pleasant name (for when it's printed in paths or error messages).

2. Picking an [explainer function](https://github.com/marick/structural-typing/wiki/Glossary#explainer-function) instead of the default "[place] should be `[name]`; it is `[value]`". 

This is made simpler by some helpers in `structural-typing.assist.predicate-defining`. Here they are in use:

```clojure
(defn member [coll]
  (pdef/compose-predicate
   (format "(member %s)" (readable/value-string coll))                  ;< 1
   #(boolean ((set coll) %))
   (pdef/should-be "%s should be a member of `%s`; it is `%s`" coll)))  ;< 2
```

The line at `1` is the name of the generated predicate, and the line at `2` creates the explanation function.

For more complicated cases, see the [existing predicates](http://marick.github.io/structural-typing/structural-typing.preds.html).

Next: [[Shorthand for required paths]]