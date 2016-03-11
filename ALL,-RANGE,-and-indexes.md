```clojure
user=> (built-like {[:a ALL] even?} {:a [1 2 3]})
[:a 0] should be `even?`; it is `1`
[:a 2] should be `even?`; it is `3`
=> nil

user=> (built-like {[:a (RANGE 1 3)] even?} {:a [1 2 3]})
[:a 2] should be `even?`; it is `3`
=> nil

user=> (built-like {[:a 2] even?} {:a [1 2 3]})
[:a 2] should be `even?`; it is `3`
=> nil
```

----------------
In a path, `ALL` identifies all elements of a collection. A path containing `ALL` can therefore lead to many individual [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value). `built-like` will check each of them separately.

The following paths will all produce leaf values `0`, `1`, and `2` when applied to the given whole values. 

```clojure
[ALL]             ; applied to `[0, 1, 2]`
[:a ALL]          ; applied to `{:a [0 1 2]}`
[:a ALL :b]       ; applied to `{:a [{:b 0} {:b 1} {:b 2}]}`
[ALL ALL]         ; applied to [ [0] [1 2] ]
```

Note in the last case that there's no assumption about the arity of the vectors. In fact, the outer vector could contain empty vectors, which would be ignored:

```clojure
[ALL ALL]         ; applied to [ [0] [] [] [1 2] ]
```

----------

`RANGE` is like `ALL` but is a function that takes two arguments: an inclusive start value and an exclusive end-value. Here's an example where `RANGE` is used to focus on a subcollection:

```clojure
user=> (type! :X {[(RANGE 1 3)] integer?})
user=> (built-like :X [:zero :one :two :three])
[1] should be `integer?`; it is `:one`
[2] should be `integer?`; it is `:two`
=> nil
```

Because this library is tolerant of missing substructures, a range that extends beyond the end of a collection is padded with `nil` (as opposed to throwing an `IndexOutOfBoundsException`). In the following, there's no error for element `2` because there's no `required-path` [check-pred](https://github.com/marick/structural-typing/wiki/Glossary#check-preds):

```clojure
user=> (built-like :X [:zero :one])
[1] should be `integer?`; it is `:one`
=> nil
```

Adding a `required-path` produces two errors

```clojure
user=> (type! :X {[(RANGE 1 3)] [required-path integer?]})
user=> (built-like :X [:zero :one])
[1] should be `integer?`; it is `:one`
[2] must exist and be non-nil
=> nil
```

---------

You can also use any integer `n`, which has the same meaning as `(RANGE n (inc n))`. (Only in 2.X)

Next: [[Explicitly branching paths]]