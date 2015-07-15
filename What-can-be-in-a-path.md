### Keywords

When values to check contain maps, those maps must always use keywords as keys. Many interchange formats like JSON or HTTP have map-like structures that use strings as keys. Clojure libraries like [Cheshire](https://github.com/dakrone/cheshire) or [ring.middleware.keyword-params](https://ring-clojure.github.io/ring/ring.middleware.keyword-params.html) make the conversion easy. Or use [keywordize-keys](https://clojuredocs.org/clojure.walk/keywordize-keys) to convert string keys.

That given, keywords in paths move from a map to the value (if any) at the given key:

```clojure
user=> (type! :X {[:a :b] integer?})
user=> (described-by? :X {:a {:b 1}})
=> true
```

### ALL

`ALL`, means that structure being examined has a collection as its value. If `ALL` is the last element of the path, type predicates apply to each one of the collection's elements:

```clojure
user=> (type! :IntArray {[ALL] integer?})
user=> (described-by? :IntArray [1 2 3 4])
true
```

When there's a type error, the index of the offending element replaces the `ALL` in the output:

```clojure



 The path is forked into paths, one for each collection value. When displayed, the index of the collection value is appended.

```clojure
user=> (type! :A-has-evens {[:a ALL] even?})
user=> (checked :A-has-evens {:a [1 2]})
[:a ALL][0] should be `even?`; it is `1`
=> nil
```

There may be be multiple `ALL` tokens in the path. However, that currently makes the index suffix less useful. The reason is that [Specter](https://github.com/nathanmarz/specter) delivers all leafs matching the path but no information about how it "got to" a particular leaf. So only one index is printed even when the path traverses more than one collection. Consider this:

```clojure
user=> (type! :DoubleNested {[:a ALL :b ALL] even?})
user=> (checked :DoubleNested {:a [{:b [4 8]} {:b [0 2]} {:b [1 2 4]}]})
[:a ALL :b ALL][4] should be `even?`; it is `1`
=> nil
```

It's up to you to figure which element is the 4th. (No fair just looking for the odd one!)

