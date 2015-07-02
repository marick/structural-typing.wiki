A type is defined by:

1. Naming one or more [[paths|All about condensed type descriptions]] into a structure.
2. Associating each path with one or more predicates that each must be true of the value at the end of the path.

At type-definition time, predicates are wrapped in a function that preserves the original behavior except when:

* the predicate would be called on `nil`. In that case, the wrapper returns `true`. That's why all predicates except for `required-key` are optional.
* the predicate throws an exception. In that case, the wrapper returns `false`.

At type-check time, a predicate that produces a falsey value is converted into an [oopsie](http://marick.github.io/structural-typing/structural-typing.oopsie.html). Within the oopsie, three keys refer to the predicate: 

* **predicate**: the original predicate (any callable)
* **predicate-string**: a friendly string, such as `even?` instead
  of `#<core$even_QMARK_ clojure.core$even_QMARK_@47a01b6e>`
* **predicate-explainer**: The explainer function associated with the
  predicate. It converts the oopsie into a friendlier form (typically a string).

Predicates can be wrapped so that they provide different values for the last two keys.

### predicate-string

You change the `predicate-string` with the `show-as` function. That's useful when your 
predicate is defined on the fly:

```clojure
user=> (type! :Address 
              {:name (show-as "short string" #(<= % 10))})

user=> (checked :Address {:name "lllllllllllllllllllllllll"})
:name should be `short-string`; it is `"lllllllllllllllllllllllll"`
=> nil
```

`show-as` doesn't change the behavior of the predicate. All it does is assoc metadata. 

### predicate-explainer

Suppose you want to reject passwords without numeric characters. You might want to log the error, but the following would be bad: 

```clojure
user=> (def good-password? (partial re-find #"\d"))
user=> (type! :Account {:password good-password?})
user=> (checked :Account {:password "fool"})
:password should be `your custom predicate`; it is `"fool"`
=> nil
```

It's bad because you know and I know and everybody knows the user will respond to the rejection by replacing an `l` with a `1` or doing something equally guessable. So we shouldn't include the bad value in the log.

Not only does the default spill the password into the log, it also has a not-so-good name for the predicate. (If I'd used `defn` instead of `def` to create `good-password?`, it would have been able to deduce a better name.) Both problems are fixed like this:

```clojure
user=> (def good-password? (->> (partial re-find #"\d")
                                (explain-with 
                                   (fn [oopsie] 
                                     (format "%s should contain a digit" 
                                             (custom/friendly-path oopsie))))))
user=> (type! :Account {:password good-password?})
user=> (checked :Account {:password "foo"})
:password should contain a digit
=> nil
```

Note the use of `->>` rather than the more typical `->`. Like `show-as`, `explain-with` takes the predicate as the second argument.

See the [predicates](http://marick.github.io/structural-typing/structural-typing.api.predicates.html) and [custom](http://marick.github.io/structural-typing/structural-typing.api.custom.html) namespaces for examples of–and utilities for–defining predicates. 

### Custom predicates

The previous examples wrapped predicates for a single use. But the same predicates can be given names, stashed in some namespace, and used in many different type descriptions. There's no need for a custom `def-custom-predicate` macro.