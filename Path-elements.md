A canonical type description looks like this: `{[`*path*`] [`*checkers*`]...}`. This page is about what can be in the *path*. 


#### In short

* Keywords and strings descend into maps and records.

    ```clojure
    (built-like {[:a] [even?]} {:a 5})  ; 5 is checked
    (built-like {["a"] [even?]} {"a" 5}) ; 5 is checked
    ```
* ALL descends into all elements of a collection.

    ```clojure
    (built-like {[ALL] [even?]} [1 2 3]) ; 1, 2, and 3 are checked
    ```

* Range descends into part of a sequential collection. Integers are the same as one-element ranges.

    ```clojure
    (built-like {[(RANGE 1 2)] [even?]} [1 2 3]) ; only 2 is checked
    (built-like {[1]           [even?]} [1 2 3]) ; only 2 is checked
    ```

* Predicates that are falsey prevent descent.

    ```clojure
    (built-like {[ALL integer?] [even?]} [:skip 8 :skip 9]) ; 8 and 9 are checked

    (built-like {[:a map? :b] [even?]} {:a [1 2 3]}) ; nothing is checked
    ;; Compare the above to:
    (built-like {[:a      :b] [even?]} {:a [1 2 3]}) 
    ;; which produces: 
    ;;    [:a :b] encountered `[1 2 3]` when a map or record was expected
    ````

#### In long

The rest of this page describes how path elements handle edge cases: `nil` values and missing parts of the structure. It also describes what types path elements consider bogus. For example, `ALL` will produce an error when applied to `1`.

The results of bogus types (like `ALL` applied to `1`) are, except for their text, indistinguishable from any other error. That is:

```clojure
user=> (built-like {[ALL ALL] [even?]} 
                   [ [1 2 3] 
                     :do-i-look-like-a-vector?])
[0 0] should be `even?`; it is `1`
[0 2] should be `even?`; it is `3`
[1 ALL] encountered `:do-i-look-like-a-vector?` when a collection was expected
=> nil
```

The handling of `nil` and missing values is customizable. For convenience, the customization is done in the checkers. Consider these type descriptions:

```clojure
{[:a] [even?]}
{[:a] [required-path even?]}
{[:a] [reject-nil even?]}
{[:a] [reject-missing even?]}
```

`required-path`, `reject-nil`, and `reject-missing` appear to be checkers, but they're not. They actually influence the handling of special cases as `built-like` descends into the whole value. That's why they're described below instead of under [[checkers]]. In what follows, note that `required-path` is the same as both `reject-nil` and `reject-missing`. The `reject-missing` behavior takes precedence.

##### Keywords and strings

Unlike Clojure, which is happy with `(:a 5)` or `(get 5 "s")`, an attempt to descend into anything other than a keyword or a map will produce an error.

By default, both missing and `nil` values are allowed. Missing keys (like `(:a {})`) are, as with Clojure, treated as nil. Moreover, since [[checkers]] ignore `nil` values, that means that both missing and nil values are, by default, not considered errors.

```clojure
user=> (built-like {[:a] [even?]} {:no-a :no-sir})
{:no-a :no-sir}
user=> (built-like {[:a] [even?]} {:a nil})
{:a nil}
```

When `reject-missing` is used, the key is required:

```clojure
user=> (built-like {[:a] [reject-missing even?]} {:no-a :no-sir})
:a does not exist
=> nil
```

When `reject-nil` is used, a `nil` key is rejected:

```clojure
user=> (built-like {[:a] [reject-nil even?]} {:no-a :no-sir})
:a has a `nil` value
=> nil
```

Moreover, since extracting a missing value from a map yields `nil`, a missing key also produces an error:

```clojure
user=> (built-like {[:a] [reject-nil even?]} {})
:a has a `nil` value
=> nil
```

Note, however, that the `reject-missing` message is better.


* to be continued *