*Important: As I get time, I'm transitioning this documentation to describe the 2.0 version. Although it requires little to no code change, 2.0 shifts some of the underlying terminology/ideas. So there might be some confusion or dead links. My apologies.*

*Pages that have been updated to 2.0 are so identified.*

## [[Real-life setup and configuration]]

## Defining types

* [[Path elements]] (the left-hand side of type maps)
* [[Checkers]] (the right-hand side)
* [[Paths from maps on the right-hand side]]
* [[Type definitions are shorthand]]

## Handling odd values encountered on the way to leaf values

* [[Misshapen structures]]
* [[Truncated structures]]
* [[The problem of nil]]

## Some shorthand
* [[Shorthand for rejecting nil and missing values]]

* [[Explicitly branching paths]]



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
* [[Checking the whole value]]
  