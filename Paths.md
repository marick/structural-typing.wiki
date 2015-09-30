A path identifies zero or more substructures within a *whole value*. Canonically, a path is a vector. If it contains a single element, the surrounding vector can be omitted. Here are simple paths:

```clojure
[:a :b :c]  ; identifies `3` in `{:a {:b {:c 3}}}`
[:a]        ; identifies `{:b 1}` in `{:a {:b 1}}`
:a          ; the same as `[:a]`

[:a 1 :b]   ; identifies `888` in `{:a [{:b 0} {:b 888}]}`]
[1]         ; identifies `11` in `[10 11 12 13]`
1           ; the same as `[1]`
```

In the examples, integers index into vectors. They can be used with any collection, though they don't make sense for sets and maps.

### Error cases 

What happens if a path extends "beyond the end" of the whole value?

No matter what the path, a `nil` whole value is rejected:

```clojure
user=> (type! :X {:a even?})
user=> (built-like :X nil)
Value is nil, and that makes Sir Tony Hoare sad
=> nil
```

The behavior for paths of integers is straightforward. When the index is out of bounds, you get a type error. That can be seen here:

```clojure
(type! :X {[1 1] even?}) 
(built-like :X []) ;=> "[1 1] is not a path into `[]`"
(built-like :X [ [00 01] ]) ;=> "[1 1] is not a path into `[[0 1]]`"
(built-like :X [ [00 01] [10] ]) ;=> "[1 1] is not a path into `[[0 1] [10]]`"
```

You get the same message when the index is applied to a non-collection:

```
(built-like :X 1) ;=> [1 1] is not a path into `1`
```



The situation for keywords is less satisfactory ***Oh darn, I just thought of a better way to handle this*** because of the Clojure feature that a keyword can be applied *anything*:

```clojure
user=> (:a 1)
nil
user=> (:a "hi mom!")
nil
user=> (get "hi mom" :a)
nil
```

This library inherits this behavior, meaning that a keyword path into a 


```clojure
```

### Display

When paths of these sort are displayed, they are shown in vector form, except that a keyword is displayed without the brackets.

```clojure
[1] should be `even?`; it is `3`
[:a :b] should be `even?`; it is `1`
:a should be `even?`; it is `1`
```

Next: [[ALL and RANGE]]