Condensed type descriptions can include [path](https://github.com/marick/structural-typing/wiki/Paths)-to-predicate-list maps. Such maps look like this:

```clojure
{[:x]     even?
 [:y]     [odd? neg?]
```

Note that a single-element predicate list can be abbreviated to just that element. The individual predicates are called *check-preds* in this library.

When the type description is "compiled", the check-preds are [lifted](https://github.com/marick/structural-typing/wiki/Glossary#lifted-predicate) to add new properties. The most important are these:

* The check-pred is not applied to `nil` values. (The current implementation follows the Clojure convention that missing values are represented as `nil`, so this means that all check-preds are [optional](https://github.com/marick/structural-typing/wiki/Incomplete-Structures#a-first-possibly-surprising-fact), except for `required-path`.)

* A check-pred that ordinarily throws an exception instead is `false`. This means that when you declare a field `pos?`, both `-1` and `"foo"` are treated the same: as not positive. 

All the check-preds are applied, even if an earlier one has failed.

Next: [[Helpful-error-messages-from-anonymous-predicates]]