*Important: As I get time, I'm transitioning this documentation to describe the 2.0 version. Although it requires little to no code change, 2.0 shifts some of the underlying terminology/ideas. So there might be some confusion or dead links. My apologies.*

*Pages that have been updated to 2.0 are so identified.*

## Real-life setup and configuration

You don't actually have to define types at all. You can always use `built-like` and friends with explicit "inline" descriptions of what you expect a structure to look like:

```clojure
(type/built-like {:x integer?, :y integer?} {...})
```

But if you want named types, this section will help you use them.

* I recommend you encapsulate groups of related types in [type repos](https://github.com/marick/structural-typing/wiki/Glossary#type-repo) that live in namespaces. The [[recommended setup]] shows how to do that, and also how to make calling `built-like` and similar functions more convenient for client code. 

* You probably don't want to print error messages to standard output. The page just linked to shows you how to make `built-like` throw exceptions instead. But you are most likely to want to pass messages to your favorite logging library. [[Using a logging library]] shows how. It also shows some simple customization of error outputs. So, for example, if your log destination handles multi-line messages nicely, you can send it log messages like this:

```clojure
       user=> (timbre-define-2/built-like :Point {:x 1.1, :color "green"})
       16-03-14 21:33:05 xylophone ERROR [timbre-define-2:?] - Type failure while checking this:
       {:x 1.1, :color "green"}

       :x should be `integer?`; it is `1.1`
       :y does not exist
```
       (It also shows how to send multiple lines.)

* Instead of using `some->` and `nil`, you might want to roll monadically and return different types for success and failure. [[Using the Either monad]] shows you how to do that. It's a tiny bit more complicated than the logging case because you have to think about the definitions of the basic functions, specifically the predicate `built-like?`. 



## Defining types

* [[Path elements]] (the left-hand side of type maps)
* [[Checkers]] (the right-hand side)
* [[Misshapen structures]]
* [[Truncated structures]]
* [[The problem of nil]]
* [[Some shorthand]]

## Some esoteric topics

* Behind the scenes: [[How checking and type definition works|How checking works]]

*Updating stopped here*

## (OLD) Defining types

* [[Paths]]
  * [[ALL, RANGE, and indexes]]
  * [[Explicitly branching paths]]
  * [[Paths from maps on the right-hand side]]
  * [[Predicates in paths]]
  * [[Error cases]]
* [[Predicate (check-pred) lists]] (the right-hand side)
  * [[Helpful error messages from anonymous predicates]]
  * [[Defining your own helpful predicates]]
* [[Shorthand for required paths]]
* [[Multiple types can be checked at once]]
  * [[Checking structure without naming types]]
* [[Checking the whole value]]
  * [[The `implies` predicate]]

## Let's talk gotchas
* [[When impossible paths are missed]]
* [[Structures are, by default, assumed to be incomplete|Incomplete Structures]]      
* [[There are no relationships between type names]]


## [[Glossary]]
