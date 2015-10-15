Consider a path like `[:a 1 :c]`. There are four possible cases when it is applied to a structure:

1. The structure **matches** the path. In this case, each of the resulting [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value) is checked by the associated [check-preds](https://github.com/marick/structural-typing/wiki/Glossary#check-preds).
     
    Here is a matching path for `[:a 1 :c]`: `{:a [{} {:c 3}]}`.

2. The structure can be **truncated**. The path extends only partway into the structure. Here are some examples for `[:a 1 :c]`:
  
    ```clojure
    {:a [{} {}]}   ; Truncated at the `:c` element of the path.
    {:a [{}]}      ; Truncated at the `1` element.
    {}             ; Truncated at `:a`.
    {:b 1}         ; Also truncated at `:a`.
    ```
    
    Truncated structures [[are not automatically in error|Incomplete structures]]. You can call for an error by making the path **required**. Here are two ways to do that:
    
    ```clojure
    (type! :X (requires [:a 1 :c]))
    (type! :X ([:a 1 :c] required-path))
    ```
     
    Note that you can easily require a prefix of an optional path:

    ```clojure
    (type! :X {[:a 1 :c] even?
               [:a 1]    required-path})
    ```

3. A structure can also make a match **impossible**, meaning that no way of adding to its "periphery"  can produce a structure that matches the path. Here are some impossible cases for the path `{:a 1 :c}`:

    ```clojure
    1            ; Despite what Clojure thinks, `(:a 1)` is nonsensical. 
    {:a 1}       ; You cannot take the second element of an integer.
    {:a [{} 1]}
    ```

    I wish that impossible structures always caused a type error, but there are [[edge cases|Requiring the existence of nested collections]] that don't. Fixing them will be hard.

4. No matter what the path, a `nil` whole value is rejected:

    ```clojure
    user=> (type! :X {:a even?})
    user=> (built-like :X nil)
    Value is nil, and that makes Sir Tony Hoare sad
    => nil
    ```

    This is a value judgement on my part.

## The problem of `nil`.

In the current implementation, we follow Clojure in making no distinction between a missing map key and one with a `nil` value. That is, given the path `[:a :b]`, all of the following are truncated:

```
{:a}
{:a {:b nil}}
{}
```

I could be persuaded to distinguish "missing" and "present-but-nil". 

Next [[Check-pred lists|Predicate-(check-pred)-lists]]