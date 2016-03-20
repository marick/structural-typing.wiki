[Condensed type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description) can have many elements. If one of them is a predicate, it is taken to be a [check-pred](https://github.com/marick/structural-typing/wiki/Glossary#check-preds) to be applied to the [whole value](https://github.com/marick/structural-typing/wiki/Glossary#whole-value).

```clojure
user=> (type! :X map?)
user=> (built-like :X {})
=> {}
user=> (built-like :X [])
Value should be `map?`; it is `[]`
=> nil
```

##### Whole-structure and substructure checks can be combined

Note that such value-wide predicates do not prevent the use of check-preds associated with more specific [paths](https://github.com/marick/structural-typing/wiki/Glossary#path). Consider this somewhat contrived example of two different ways to complain about the same problem:

```clojure
user=> (type! :X map? {:x even?})
user=> (built-like :X 3)
:x encountered `3` when a map or record was expected
Value should be `map?`; it is `3`
=> nil
```

##### As elementary type definitions

One way to use whole-value checks is to define simple multi-predicate types:

```clojure
user=> (type! :PosOdd odd? pos?)
user=> (built-like :PosOdd 3)
=> 3
user=> (built-like :PosOdd 4)
Value should be `odd?`; it is `4`
=> nil
```

... that will later apply to fields in complex structures:

```clojure
user=> (type! :X {:a (includes :PosOdd)})
user=> (built-like :X {:a 4})
:a should be `odd?`; it is `4`
nil
```

##### Canonicalization

These two type descriptions are equivalent:

```clojure
(type! :Odd odd?)
(type! :Odd {[] [odd?]})
```
