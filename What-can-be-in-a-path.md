### Keywords

When values to check contain maps, those maps must always use keywords as keys. Many interchange formats like JSON or HTTP have map-like structures that use strings as keys. Clojure libraries like [Cheshire](https://github.com/dakrone/cheshire) or [ring.middleware.keyword-params](https://ring-clojure.github.io/ring/ring.middleware.keyword-params.html) make the conversion easy. Or use [keywordize-keys](https://clojuredocs.org/clojure.walk/keywordize-keys) to convert string keys.

That given, keywords in paths move from a map to the value (if any) at the given key:

```clojure
user=> (type! :X {[:a :b] integer?})
user=> (described-by? :X {:a {:b 1}})
=> true
```

### ALL

`ALL` means that structure being examined has a collection as its value. If `ALL` is the last element of the path, type predicates apply to each one of the collection's elements:

```clojure
user=> (type! :IntArray {[ALL] integer?})
user=> (described-by? :IntArray [1 2 3 4])
true
```

When there's a type error, the index of the offending element replaces the `ALL` in the output:

```clojure
user=> (checked :IntArray [999 :a 888 "s"])
[1] should be `integer?`; it is `:a`
[3] should be `integer?`; it is `"s"`
=> nil
```

`ALL` can be used with sets or maps. In those cases, the indexes are still included, but they probably aren't useful in identifying the erring elements:

```clojure
user=> (checked :IntArray #{999 :a 888 "s"})
[0] should be `integer?`; it is `"s"`
[3] should be `integer?`; it is `:a`
=> nil
```

Two or more `ALL` elements refer to nested vectors:

```clojure
user=> (type! :D2 {[ALL ALL] integer?})
user=> (checked :D2 [  [0 :elt-0-1] [:elt-1-0] [] [0 0 :elt-3-2]])
[0 1] should be `integer?`; it is `:elt-0-1`
[1 0] should be `integer?`; it is `:elt-1-0`
[3 2] should be `integer?`; it is `:elt-3-2`
=> nil
```

When structures contain both maps and (other) collections, both `ALL` and keywords can be used in paths:

```clojure
user=> (type! :Nesty {[:x ALL ALL :y] integer?})
user=> (checked :Nesty {:x [ [{:y 1}] [{:y :notint}]]})
[:x 1 0 :y] should be `integer?`; it is `:notint`
=> nil
```

Types like `:Nesty` will object to structures that don't have the required nesting:

```clojure
user=> (checked :Nesty {:x [1]})
[:x ALL ALL :y] is not a path into `{:x [1]}`
=> nil
```

##### ALL matches maps

There can be cases where `check` does what you said, not what you meant. Consider this:

```clojure
user=> (checked :Nesty {:x [ {:y 1} ]})
=> {:x [{:y 1}]}
```

Although there's a level of nesting missing, the structure still checks out. Why? Remember that `ALL`
applies to any collections. Therefore, `checked` descends the structure as follows:

1. Via `:x`, it discovers the single-element vector `[{:y 1}]`.
2. Via the first `ALL`, it will discover the map `{:y 1}`.
3. The second `ALL` looks for all element of the map. In Clojure, "all elements of a map" means all key-value pairs. Thus, it discovers [:y 1].
4. It now descends into what you meant (when defining `:Nesty`) to be a map (but isn't). It does that via the equivalent of `(get [:y 1] :y)`. Which is `nil`.

Since the `integer?` predicate is optional, `checked` has no reason to complain.

What happens if you make the check required?

```clojure
(type! :Nesty {[:x ALL ALL :y] [required-key integer?]})
user=> (checked :Nesty {:x [ {:y 1} ]})
[:x 0 0 :y] must exist and be non-nil
=> nil
```

That's not a perfect error message since it refers to index 0 of a map (the second 0). But it's good enough, I think.

### RANGE

`RANGE` is like `ALL`, but only passes through a subrange of the collection it applies to. Consider this use of `ALL`:

```clojure
user=> (type! :ALL {[ALL] even?})
user=> (checked :ALL [:wrong 4 2 :wrong])
[0] should be `even?`; it is `:wrong`
[3] should be `even?`; it is `:wrong`
nil
```

To exclude checking of the `:wrong` elements, use `RANGE` like this:

```clojure
user=> (type! :R {[(RANGE 1 3)] even?})
user=> (checked :R [:wrong 4 2 :wrong])
[:wrong 4 2 :wrong]
```

Note that the value at `RANGE`'s first index (`1` above) is included and the value at the second (`3`) is not. 

As you should expect, `RANGE` can be used with other path elements, including `ALL`:

```clojure
user=> (type! :R {[ALL :x (RANGE 1 3)] even?})
user=> (checked :R [ {:x [:ignored 4 2]} 
                     {:x [:ignored 1 2 :ignored]}])
[1 :x 1] should be `even?`; it is `1`
nil
```

Every element in the `RANGE` must exist. If the collection is too short, the type-check fails:

```clojure
user=> (type! :SECOND-AND-THIRD {[(RANGE 1 3)] pos?})
user=> (checked :SECOND-AND-THIRD [:ignored 1 2]) ; this is long enough
[:ignored 1 2]
user=> (checked :SECOND-AND-THIRD [:ignored 1]) ; this isn't.
[(RANGE 1 3)] is not a path into `[:ignored 1]`
nil
```

In more complex structures, the error message is annoyingly unspecific. Sorry about that.

### Predicates

Predicates in paths can be used to filter potential values. Here's how to describe even and odd numbers separately:

```clojure
user=> (type! :Odder {[ALL even?] neg?, [ALL odd?] pos?})
user=> (checked :Odder [4 -3 2 -1])
[0 even?] should be `neg?`; it is `4`
[2 even?] should be `neg?`; it is `2`
[1 odd?] should be `pos?`; it is `-3`
[3 odd?] should be `pos?`; it is `-1`
```