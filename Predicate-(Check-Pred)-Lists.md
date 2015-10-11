Condensed type descriptions can include path-to-check-preds maps. Such maps look like this:

```clojure
{[:x]     even?
 [:y]     [odd? neg?]
```

Note that a single-element predicate list can be abbreviated to just that element.