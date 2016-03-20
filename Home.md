*Important: As I get time, I'm transitioning this documentation to describe the 2.0 version. Although it requires little to no code change, 2.0 shifts some of the underlying terminology/ideas. So there might be some confusion or dead links. My apologies.*

*Pages that have been updated to 2.0 are so identified.*

## [[Real-life setup and configuration]]

## Paths and checkers 

Internally, the library works with [canonical type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description). A canonical type description is just a map with [paths](https://github.com/marick/structural-typing/wiki/Glossary#path) as keys and vectors of functions ([checkers](https://github.com/marick/structural-typing/wiki/Glossary#checkers)) as values. 

Each path is used to descend into a [whole value](https://github.com/marick/structural-typing/wiki/Glossary#whole-value) to discover a set of [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value) that are checked by the checkers. 

* [[Path elements]] (what can be in the left-hand side)
* [[Checkers]] (what can be in the right-hand side)

## Descending into structures

The happy path is when the path matches the whole value. What happens, though, when the next path element is `:a` and the descent is positioned at a vector? Or if the path `[:a :b :c]` is applied to the empty map?

* [[Misshapen structures]]
* [[Truncated structures]]
* [[The problem of nil]]

## Shorthand for condensed type descriptions

Although you can, and often do, use canonical type descriptions, you'll often instead compose them out of a sequence of [condensed type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description), such as this:

```clojure
(type! :X record? {:a even?} (requires :a :b))
```

* [[Rejecting nil and missing values]]
* [[Paths from maps where checkers belong|Paths from maps on the right-hand side]]
* [[Including type signifiers in type definitions]] (Building lines out of points)
* [[Explicitly branching paths]]
* [[Describing the whole value|Checking the whole value]]


## Some esoteric topics

* [[Better error messages from anonymous checkers]]
* [[Overriding default error explanations]]
* Behind the scenes: [[How checking and type definition works|How checking works]]
* [[The `implies` predicate]]

## [[Glossary]]


[[old pages]]

