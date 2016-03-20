#### canonical type description

A canonical type description is a map from [paths](#path) to vectors of [checkers](#checker). Here is a typical example:

```clojure
{[:a]     [required-path even?]
 [:b ALL] [integer?]}
```

You can see a type's canonical description with [`description`](http://marick.github.io/structural-typing/structural-typing.type.html#var-description).

#### checker

A term used for predicates used on the right-hand sides of a [canonical type description](#canonical-type-description). In the following, `string?`, `pos?`, `even?`, and the anonymous function are all checkers:

    {:a [required-path string?]
     :b [pos? even?]
     :c [(show-as "small" #(< (count %) 5))]}

`required-path` is a so-called [pseudo-checker](#pseudo-checker). It, `reject-nil`, and `reject-missing`, actually affect what happens during path traversal, rather than checking the results of a traversal.

#### condensed type description

A condensed type description is a more concise way of writing a [canonical type description](#canonical-type-description). Here's an example:

```clojure
   (requires :a [:b :c] :x :y)
   {:a even?)
   {(each-of :x :y) integer?}
```

Note that there are many pieces, more than one of which can refer to the same key; utility functions (`requires`, `each-of`) that avoid repetition; and singleton lists can be abbreviated to their single element (`:a` instead of `[:a]`, `even?` instead of `[even?]`).

When a type is placed in a [type repo](#type-repo), the original description is also stored. It can be retrieved with [`origin`](http://marick.github.io/structural-typing/structural-typing.type.html#var-origin).

#### explainer function

(Only relevant to predicate writers)

Every [lifted](#lifted-predicate) [checker](#checker) produces a set of [oopsies](#oopsie) when it fails. Each oopsie contains an explainer function, associated with the lifted checker, that converts the oopsie into a string.

#### leaf value

Type descriptions contain paths that descend through a structure. The value at the end of the descent is a leaf value. These are the values that are passed to the checkers.

#### lifted predicate

(Only relevant to predicate writers)

Predicates that appear in the right-hand side of a [canonical type description](#canonical-type-description) are modified to react differently in two cases:

1. They always return `true` for `nil` values.
2. If they throw and exception, the result is coerced to `false`.

They are also changed so that they take "extended values" as arguments and produce [oopsies](oopsie) as results. An extended value contains the [whole value](whole-value) that was passed to `built-like`, the [path](#path) that was applied to find a substructure, and the [leaf value](#leaf-value) that is the substructure. The original predicate is applied to the substructure. If it returns `false`, it is converted to a vector with a single oopsie; if `true`, an empty vector. Oopsies contain both the original extended values and information about the failure.

Some functions in `structural-typing.preds` produce more than one oopsie. They're not true predicates but rather functions defined to be "pre-lifted". You will probably not need to write such functions.

#### oopsie

(Only relevant to predicate writers)

An oopsie represents the failure of a [checker](#checker) to accept a [leaf value](#leaf-value), or it represents `built-like`'s inability to fully follow a [path](#path) into the [whole value](#whole-value). It contains the information necessary to produce pleasing error messages. Oopsies are defined [here](http://marick.github.io/structural-typing/structural-typing.assist.oopsie.html#var-oopsie).

#### path

A path is a declarative program for descending into a structure to produce zero or more [leaf values](#leaf-value). For example, `[:a ALL :b]` takes a map, selects the `:a` value, expects to find a collection of some sort, selects all the elements, and - from each of them - selects the `:b` value.

#### pseudo-checker 

Pseudo-checkers `required-path`, `reject-missing`, and `reject-nil` appear alongside [checkers](#checker) in a [canonical type description](#canonical-type-description), but their purpose is actually to modify how `built-like` applies a [path](#path) to a [whole value](#whole-value). `reject-missing` causes `built-like` to report errors for truncated structures; `reject-nil` causes it to produce errors when `nil` is encountered; and `required-path` is the union of the previous two.

#### pipeline

A series of functions that transforms one [whole value](#whole-value) into another. A pipeline may be a simple function built out of threading operators, like `(-> wv step1 step2 step3)`, or it may describe the behavior of an entire service. In either case, it can be useful to check the whole value at the beginning of the pipeline (to protect against bad input), at the end (to detect bugs), and at intermediate steps (for concise documentation of what the step produces).

#### type-repo

A type repo holds a map from the name of a type (keywords or strings) to a function that checks it. That function is "compiled" from the [canonical type description](#canonical-type-description). You can see a type's canonical description with [`description`](http://marick.github.io/structural-typing/structural-typing.type.html#var-description). 

A type-repo also holds configuration info like how type errors should be handled. 

There is a predefined global type repo that is manipulated with [type!](http://marick.github.io/structural-typing/structural-typing.global-type.html#var-type.21). For production use, you'll probably thread the [empty-type-repo](http://marick.github.io/structural-typing/structural-typing.type.html#var-empty-type-repo) through a series of calls to [named](http://marick.github.io/structural-typing/structural-typing.type.html#var-named).  

#### whole value

The whole value is the value passed to `built-like`. Most often, the type description will apply [checkers](#checker) to individual substructures (leaf values) of the whole value.