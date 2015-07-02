A types is defined by:

1. Naming one or more [[paths|All about condensed type descriptions]] into a structure.
2. Associating each path with one or more predicates that each must be true of the value at the end of a path.

At type-definition time, predicates are wrapped in a function that preserves the original behavior except when:

* the predicate would be called on `nil`. In this case, the wrapper returns `true`. That's why all predicates except for `required-key` are optional.
* the predicate throws an exception. In this case, the wrapper returns `false`.

At type-check time, a predicate that produces a falsey value is converted into an [oopsie](http://marick.github.io/structural-typing/structural-typing.oopsie.html). Within that structure, three keys refer to the predicate: 

* **predicate**: the original predicate (any callable)
* **predicate-string**: a friendly string, such as `even?` instead
  of `#<core$even_QMARK_ clojure.core$even_QMARK_@47a01b6e>`
* **predicate-explainer**: The explainer function associated with the
  predicate. It is applied to the oopsie. It usually produces a string, 
  but it could produce anything that your custom failure handler handles.

The two latter keys can be changed for a particular use of a predicate.

### predicate-string

You change the `predicate-string` with the `show-as` function. That's useful when your 
predicate is defined on the fly:

```clojure
user=> (global/type! :Address {:name (->> #(<= % 10) (type/show-as "short-string"))})
user=> (type/checked :Address {:name "lllllllllllllllllllllllll"})
:name should be `short-string`; it is `"lllllllllllllllllllllllll"`
=> nil
```

(Note the use of `->>` instead of the more common `->`.)

`show-as` doesn't change the behavior of the predicate. All it does is assoc metadata. 

### predicate-explainer

Suppose you want to reject passwords without numeric characters. You might want to log the error, but you probably don't want to include the bad password in the log (because you know the user is just going to replace an `l` with a `1` or do something equally guessable). This predicate doesn't suffice:

```clojure
user=> (def good-password? (partial re-find #"\d"))
user=> (global/type! :Account {:password good-password?})
user=> (type/checked :Account {:password "foo"})
:password should be `your custom predicate`; it is `"foo"`
=> nil
```

Not only does it spill the password into the log, it also has a not-so-good name for the predicate. (If I'd used `defn` instead of `def`, it would have been able to deduce a better name.) Both problems are fixed like this:

```clojure
user=> (def good-password? (->> (partial re-find #"\d")
                                (type/explain-with 
                                   (fn [oopsie] 
                                     (format "%s should contain a digit" 
                                             (custom/friendly-path oopsie)))))))
user=> (global/type! :Account {:password good-password?})
user=> (type/checked :Account {:password "foo"})
:password should contain a digit
=> nil
```

See the [predicates](http://marick.github.io/structural-typing/structural-typing.api.predicates.html) and [custom](http://marick.github.io/structural-typing/structural-typing.api.custom.html) namespaces for examples of–and utilities for–defining predicates. 

### Custom predicates

There's no implementation difference between supplying a custom name or explainer function to a predicate in a type definition and creating a custom, well-explained predicate for use in many type definitions. You use `show-as` and `explain-with` in each case.  