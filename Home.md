*Important: As I get time, I'm transitioning this documentation to describe the 2.0 version. Although it requires little to no code change, 2.0 shifts some of the underlying terminology/ideas. So there might be some confusion or dead links. My apologies.*

*Pages that have been updated to 2.0 are so identified.*

## [[Real-life setup and configuration]]

## Paths and checkers

Here are three examples of the use of `built-like`:

```clojure
(built-like :Point {...})
(built-like [:Colorful :Point] {...})
(built-like [(requires :a :b) {:a odd?}] {...})
```

In the first example, `built-like` is given a [type signifier](https://github.com/marick/structural-typing/wiki/Glossary#type-signifier). ("Signifier" just means "name", but it's a string easier to search for in the source.) That signifier is looked up in a [type-repo](https://github.com/marick/structural-typing/wiki/Glossary#type-repo). (When one is not explicitly given, a default one is used.) The result of the lookup is a compiled [canonical type description](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description) (explained in a moment).

The second example shows that `built-like` can work with more than one type at a time. It produces the same errors as it would for both taken individually. 

The third example shows it taking two [condensed type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description). They are combined into a single canonical description which, in this case, would look like this:

```clojure
{[:a] [required-path odd?]
 [:b] [required-path]}
```

A canonical type description is just a map with paths as keys and vectors of checkers as values. 

Each path is used to descend into a [whole value](https://github.com/marick/structural-typing/wiki/Glossary#whole-value) to discover a set of [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value) that are checked by the checkers. 

* [[Path elements]] (what can be in the left-hand side)
* [[Checkers]] (what can be in the right-hand side)

Importantly, canonical type descriptions contain *no* type signifiers. That's the essence of structural typing: type names are ephemeral. If my `:Line` type, built by including `:Point` elements, produces the same canonical type description as your `:Strecke` that uses `:Punkt` elements, they are the same type.

## Descending into structures

The happy path is when the path matches the whole value. What happens, though, when the next path element is `:a` and the descent is positioned at a vector? Or if the path `[:a :b :c]` is applied to the empty map?

* [[Misshapen structures]]
* [[Truncated structures]]
* [[The problem of nil]]

## Shorthand for condensed type descriptions

* [[Rejecting nil and missing values]]
* [[Paths from maps where checkers belong|Paths from maps on the right-hand side]]
* [[Including type signifiers in type definitions]] (Building Lines out of Points)
* [[Explicitly branching paths]]
* [[Describing the whole value|Checking the whole value]]


## Some esoteric topics

* [[Better error messages from anonymous checkers]]
* [[Overriding default error explanations]]
* Behind the scenes: [[How checking and type definition works|How checking works]]
* [[The `implies` predicate]]


## Let's talk gotchas
* [[When impossible paths are missed]]
* [[Structures are, by default, assumed to be incomplete|Incomplete Structures]]      
* [[There are no relationships between type names]]


## [[Glossary]]


## (OLD) Defining types

* [[Paths]]
  * [[ALL, RANGE, and indexes]]
  * [[Predicates in paths]]
  * [[Error cases]]
* [[Predicate (check-pred) lists]] (the right-hand side)
  * [[Helpful error messages from anonymous predicates]]
  * [[Defining your own helpful predicates]]
* [[Shorthand for required paths]]
* [[Multiple types can be checked at once]]
  * [[Checking structure without naming types]]

  