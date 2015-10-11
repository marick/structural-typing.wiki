Note that you can declare "compound elementary types" like this:

```clojure
user=> (type! :PosOdd odd? pos?)
user=> (built-like :PosOdd 4)
3
user=> (built-like :PosOdd 4)
Value should be `odd?`; it is `4`
nil
```

And use them later, like:

```clojure
user=> (type! :X {:a (includes :PosOdd)})
user=> (built-like :X {:a 4})
:a should be `odd?`; it is `4`
nil
```