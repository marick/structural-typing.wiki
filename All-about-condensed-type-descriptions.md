`named` and `type!` produce, compile, and store *type descriptions*. Here is a type description:

```clojure
{[:x] [required-key integer?]
 [:y] [required-key integer?]
 [:rgb :r] [integer?]
 [:rgb :g] [integer?]
 [:rgb :b] [integer?]}
```

Type descriptions are maps from *paths* to sequences of predicates. Paths are the same as the ones processed by [Specter](https://github.com/nathanmarz/specter). At the moment, however, only keywords and Specter's `ALL` print nicely in diagnostic output.

Type descriptions can be combined. When they are, the predicate sequences are concatenated. Thus the first two descriptions below combine into the third:

```clojure
{[:x] [required-key]}
{[:x] [even?]}

{[:x] [required-key even?]}
```

*Condensed type descriptions* are terser or more usable ways to create other type descriptions. For example, singleton paths or predicate sequences can be replaced by their single element. The following two are equivalent:

```clojure
{[:x] [even?]}
{ :x   even? }
```

Whereas type descriptions are flat structures, condensed type descriptions can be nested:

```clojure
{[:refpoint :x] [integer?]
 [:refpoint :y] [integer?]}

{:refpoint {:x integer? 
            :y integer?}}
```

This nesting allows type descriptions to refer to earlier ones:

```clojure
(type! :Point {:x integer? :y integer?})
(type! :X {:refpoint (includes :Point)}
          {:refpoint {:color integer?}})
```

Paths whose endpoints use the same predicates can be merged. The following is the same as the two descriptions above:

```clojure
{[:refpoint [:x :y]] integer?}
```

For values that are unconstrained except that they must exist, you can avoid repeatedly typing `required-key` by listing the required keys in a vector:

```clojure
(type! :Point [:x :y])
```

That allows type descriptions to be in two parts: one about what keys are required, one about properties to check on keys that exist (whether or not they're required).

```clojure
(type! :Point [:x :y] 
              {:x integer? :y integer?, :color string?})
```

## Condensed paths

The simplest path is a single keyword. It is the same as a vector containing that keyword.

A sequence of keywords has the same meaning as the second argument to `get-in`. 

An element of a path may be a vector, called a *fork*. The fork converts a single path into N paths, illustrated by these examples:

* `[:a [:b1 :b2] :c]` means these paths: `[:a :b1 :c]` and `[:a :b2 :c]`.
* `[:a [:b1 :b2] [:c1 :c2]]` means four paths: 
```clojure
     [:a :b1 :c1]
     [:a :b2 :c1]
     [:a :b1 :c2]
     [:a :b2 :c2]
```

An element of a path may be the special token `ALL`, which means that the previous key has a collection as its value. The path is forked into paths, one for each collection value. When displayed, the index of the collection value is appended.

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

## Maps

A full type description is a single-level map from paths to a sequence of predicates:

```clojure
{[:color] [string?]
 [:points ALL :x] [required-key integer?]
 [:points ALL :y] [required-key integer?]}
```

For convenience, single-element paths and predicate sequences can be condensed to an atom:

```clojure
{:color string? ...}
```

Forks in paths can be used:

```clojure
(use '[structural-typing type global-type])
user=> (type! :Figure {[:points ALL [:x :y]] [required-key integer?]})
user=> (checked :Figure {:points [{:x "1"}]})
[:points ALL :y] must exist and be non-nil
[:points ALL :x] should be `integer?`; it is `"1"`
=> nil
```

Maps may be nested, in which case, they are flattened. The following are equivalent:

```clojure
{:point {:x  odd?,         :y  even?}}
{[:point :x] odd?, [:point :y] even?}
```

Previously defined types can be substituted in, as follows:

```clojure
(type! :Point {:x integer? :y integer?})
(type! :Figure {:points ALL (includes :Point)})
```

This is just shorthand for nesting maps; it means exactly the same thing as nesting the definition of `:Point` at the place where it's included. 

## Vectors

A vector is used as a shorthand way to mark paths as required. When supplied to `named` or `type!`, each element of the vector is treated as a path and converted into the appropriate map. For example, this:

```clojure
(type! :X [:x [:y :z]])
```

... means the same as:

```clojure
(type! :X {[:x] [required-key]
           [:y :z] [required-key]})
```

The elements of the vector can also be paths with forks. This:

```clojure
(type! :X [:x [:a [:b1 :b2] :c]]) 
```

... is the same as this:

```clojure
(type! :X {[:x] [required-key]
           [:a :b1 :c] [required-key]
           [:a :b2 :c] [required-key]}
```

Three different kinds of semantics for the same syntax is... not ideal. For readability, you can replace the outermost brackets with `requires` and the forking brackets with `forks`:

```clojure
(type! :X (requires :x 
                    [:a (forks :b1 :b2) :c])) 
```

You can include a map within one of the required-element paths, as long as it is in the last position. That means that the paths of that map are required; all other predicates are ignored. Here's an example:

```clojure
(def kvs {:x even?
          :y {:z even?}
          [:a :b :c] even?})
(type! :X (requires [:p1 :p2 kvs]))
```

That has the same meaning as this:

```clojure
(type! :X {[:p1 :p2 :x] [required-key]
           [:p1 :p2 :y :z] [required-key]
           [:p1 :p2 :a :b :c] [required-key]})
```

... as you can see from this:

```clojure
user=> (checked :X {})
[:p1 :p2 :a :b :c] must exist and be non-nil
[:p1 :p2 :y :z] must exist and be non-nil
[:p1 :p2 :x] must exist and be non-nil
=> nil
```

It's important to note that the `even?` predicates are ignored:

```clojure
user=> (checked :X {:p1 {:p2 {:x 1
                              :y {:z 1}
                              :a {:b {:c 1}}}}})
=> {:p1 {:p2 {:y {:z 1}, :x 1, :a {:b {:c 1}}}}}
```

As with maps, you can `include` another type to make all of its paths required:

```clojure
user=> (type! :A {:x even?
              :y {:z even?}
              [:a :b :c] even?})
user=> (type! :X (requires [:p1 :p2 (includes :A)]))
user=> (checked :X {})
[:p1 :p2 :x] must exist and be non-nil
[:p1 :p2 :y :z] must exist and be non-nil
[:p1 :p2 :a :b :c] must exist and be non-nil
nil

```

It's not at all clear to me that it's a good idea to include a type *T* that has paths that are not required, thus making them required in the including type. It's probably better to 

## Combining condensed type descriptions
