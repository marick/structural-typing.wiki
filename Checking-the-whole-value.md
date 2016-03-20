[Condensed type descriptions](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description) can have many elements. If one of them is a predicate, it is taken to be a [checker](https://github.com/marick/structural-typing/wiki/Glossary#checker) to be applied to the [whole value](https://github.com/marick/structural-typing/wiki/Glossary#whole-value).

```clojure
user=> (type! :X map?)
user=> (built-like :X {})
=> {}
user=> (built-like :X [])
Value should be `map?`; it is `[]`
=> nil
```

##### Whole-structure and substructure checks can be combined

Note that such value-wide predicates do not prevent the simultaneous use of more specific [paths](https://github.com/marick/structural-typing/wiki/Glossary#path). Here's an example of both asserting that a structure is a record and that it has particular contents:

```clojure
user=> (type! :X record? {:x even?})
user=> (built-like :X {:x 1})
:x should be `even?`; it is `1`
Value should be `record?`; it is `{:x 1}`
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
