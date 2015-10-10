A predicate may appear in a path expression:

```clojure
(type! :X [:a pos?] [even?])
```

This expression ensures that a negative value of `:a` will not be tested to see if it's `even?`. 

More generally, predicates are used to filter out values that do not match the path expression. For example, consider this:

```clojure
(type! :X [:a ALL pos?] [even?])
```

[show example]
[contrast to implies]?
[unlike predicates, doesn't automatically deal with nils and exceptions.]

Not super useful because....

Note: you don't need to protect predicates from bogus values:

```clojure
(type! :X [:a integer?] [pos?])
```

