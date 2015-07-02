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

*Condensed type descriptions* are terser or more usable ways to create other type descriptions. A condensed type description can be a *vector* that abbreviates the description of required types. It may also be a *condensed map* that contains *condensed paths* as keys.


## Condensed paths

The simplest condensed path is a single keyword. It is the same as a vector containing that keyword.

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

If you're the sort of person who likes words, you can use `forks` instead of the explicit vector:

```clojure
[:a (forks :b1 :b2) (forks :c1 :c2)]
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

Internally, a type description must be a single-level map from paths to a sequence of predicates:

```clojure
{[:color] [string?]
 [:points ALL :x] [required-key integer?]
 [:points ALL :y] [required-key integer?]}
```

For convenience, single-element paths and predicate sequences can be condensed to an atom:

```clojure
{:color string? 
 ...}
```

Forking paths can be used:

```clojure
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
(type! :Figure {[:points ALL] (includes :Point)})
```

(The name `includes` is supposed to remind you that the map expected in that position may have keys beyond what `:Point` requires.)

This is just shorthand for nesting maps; it means exactly the same thing as nesting the definition of `:Point` at the place where it's included: 

```clojure
(type! :Figure {[:points ALL] {:x integer? :y integer?}})
```

In particular, no reference to the signifier `:Point` remains in the processed map.


## Vectors

A vector is used as a shorthand way to mark paths as required. When supplied to `named` or `type!`, each element of the vector is treated as a condensed path and converted into the appropriate map. For example, this:

```clojure
(type! :X [:x [:y :z]])
```

... means the same as:

```clojure
(type! :X {[:x] [required-key]
           [:y :z] [required-key]})
```

I personally find the vectors within vectors unsightly. I use `requires` instead:

```clojure
(type! :X (requires :x [:y :z]))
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

In such a case, I'd *definitely* use `forks` and `requires`:

```clojure
(type! :X (requires :x 
                    [:a (forks :b1 :b2) :c])) 
```

### An iffy vector feature

I'm not sure if this notation is a good idea, but I offer it for your consideration. Let's return to `:Point`:

```clojure
(type! :Point
       [requires :x :y]
       {:x integer? :y integer?})
```

Suppose we want to define a `:Line` type that has two points and a required color. Here's one way:

```clojure
(type! :Line
       [:start :end :color]
       {:color string?
        :start (includes :Point)
        :end (includes :Point)})
```

To my mind, there's a difference between `:start` (or `:end`) and `:color`. With the former, we're saying we're requiring something we already know about. With the latter, we're constraining a new field. It seems perhaps that the "old news" should be confined to the vector. We can do that by adding the `:Point` definition to the end of a path:

```clojure
(type! :Line
       (requires [:start (includes :Point)]
                 [:end (includes :Point)]
                 :color)
       {:color string?})
```

A map-terminated path inside a vector-style condensed description splits into two condensed descriptions. The clause `(requires [<path-elt>... <map>])` expands into these two:

```clojure
(requires [<path-elt>...])
{[<path-elt>..] <map>}
```

The case for this notation is perhaps a bit more compelling when defining a colorful `:Figure` made up of a collection of points:

```
(type! :Figure 
       (requires :color
                 [:points ALL (includes :Point)])
       {:color string?})
```

Frankly, there's a case to be made to forget all the vector description nonsense and just use maps throughout:

```clojure
(type! :Figure
       {:color [required-key string?]
        [:points ALL] [required-key (includes :Point)]})
```

You pays your money, and you takes your chance.