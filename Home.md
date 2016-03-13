*Important: As I get time, I'm transitioning this documentation to describe the 2.0 version. Although it requires little to no code change, 2.0 shifts some of the underlying terminology/ideas. So there might be some confusion or dead links. My apologies.*

*Pages that have been updated to 2.0 are so identified.*

Configuration       
* [[Recommended setup]] (including throwing explanations rather than printing them)
* [[Using a logging library]] (including customization of how errors are reported)
* [[Using the Either monad]] (and slightly more involved customization)

Things you should not forget

* [[Structures are, by default, assumed to be incomplete|Incomplete Structures]]      
* [[There are no relationships between type names]]

Defining types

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

Gotchas
* [[When impossible paths are missed]]

[[Glossary]]
