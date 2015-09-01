The basic datatype is a **type description**, which is a hashmap from *path* keys to a *leaf description* values:

```clojure
(type! :Point {[:x] [required-key integer?]
               [:y] [required-key integer?]})
```

A **path** is a vector that ideantifies zero or more *leaf
values* within a *whole value*. An empty path identifies the whole value itself.

```clojure
user=> (type! :String {[] [string?]})
user=> (checked :String "foo")
=> "foo"
```

The different path elements are described in [[LINK]].

Type descriptions do not have to be the complete description of a
type. Several partial descriptions can be composed into a single type
type description. Both of the following are equivalent to the above
description of `:Point`:

```clojure
(type! :Point {[:x] [required-key integer?]}
              {[:y] [required-key integer?]})

(type! :Point {[:x] [required-key]}
              {[:x] [integer?]}
              {[:y] [required-key]}
              {[:y] [integer?]})
```

Note that when a path appears twice, its leaf descriptions are combined.


Paths can be written as **condensed paths**. There are two main
condensations. A single-element path can be abbreviated to that
element. The following two paths are the same:

```clojure
[:x]
:x
```

When two leaf values should have the same leaf description, it's often possible to
combine two paths into one **forking path**. Here is another way of writing the same `:Point` as before:

```clojure
(type! :Point {[[:x :y]] [required-key integer?]})
```

It is sometimes useful to embed the paths from one type in
another. Suppose you have a point, as above, and you want a variant where the coordinates are positive. You can do this:

```clojure
(type! :Point {[[:x :y]] integer?})
(type! :UpperRight {(paths-into :Point) pos?})

```


See [[LINK]] for more about condensed paths.

A **leaf description** is a vector of zero or more functions.  (As a
convenience, if there is only a single element, it need not be
included in a vector.)  A truthy value means the leaf value is valid
(so far as that predicate is concerned); a falsey value is a failure.

A map that contains condensed paths is called a **condensed type
description** (as opposed to just a type description). There are also
forms of condensed type descriptions contain information about both a
path and its leaf description.

A vector that stands alone (not within a map) is considered to contain
N paths to required keys. That is, this:

```clojure
[:a :b :c]
```

... is equivalent to this:

```clojure
{[:a] [required-key]
 [:b] [required-key]
 [:c] [required-key]}
... 

A keyword that stands alone means the same thing as a singleton vector containing it.

The other variant is most easily explained with an example. Suppose that you want to define a `:Line` in terms of `:Points`. Both the start and end of the line are points. That can be described this way:

```clojure
(type! :Line {[[:start :end]] (includes :Point)})
```

This concatenates the different paths of a :Point to the keywords in the path part of the type description, and gives the resulting four paths the leaf descriptions from `:Point`. The end result can be see with `description`:

```clojure
user=> (description :Line)
{[:start :x] [integer?],
 [:end :x] [integer?],
 [:start :y] [integer?],
 [:end :y] [integer?]}
```

