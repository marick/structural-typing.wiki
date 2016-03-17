*Updated to 2.0 - note that 2.0 path elements are a superset of 1.0*

A canonical type description looks like this: `{[`*path*`] [`*checkers*`]...}`. This page is about what can be in the *path*. For readability, the brackets will be omitted sometimes: `{:a even?}` instead of `{[:a] [even?]}`.

* **Keywords** and **strings** descend into maps and records.

    ```clojure
    (built-like {:a even?} {:a 5})  ; 5 is checked
    (built-like {"a" even?} {"a" 5}) ; 5 is checked
    ```
* **ALL** descends into all elements of a collection.

    ```clojure
    (built-like {[ALL] even?} [1 2 3]) ; 1, 2, and 3 are checked
    ```

* **RANGE** descends into part of a sequential collection. Integers are the same as one-element ranges.

    ```clojure
    (built-like {[(RANGE 1 2)] even?} [1 2 3]) ; only 2 is checked
    (built-like {[1]           even?} [1 2 3]) ; only 2 is checked
    ```

* **Predicates** that are falsey prevent descent.

    ```clojure
    (built-like {[ALL integer?] even?} [:skip 8 :skip 9]) ; 8 and 9 are checked

    (built-like {[:a map? :b] even?} {:a [1 2 3]}) ; nothing is checked
    ;; Compare the above to:
    (built-like {[:a      :b] even?} {:a [1 2 3]}) 
    ;; which produces: 
    ;;    [:a :b] encountered `[1 2 3]` when a map or record was expected
    ````

