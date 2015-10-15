... This is an unfinished page ...


Normally, [check-preds](https://github.com/marick/structural-typing/wiki/Glossary#check-preds) are all-or-nothing. For example:

```clojure
user=> (type! :Odd integer? odd?)
user=> (built-like :Odd "foo")
Value should be `integer?`; it is `"foo"`
Value should be `odd?`; it is `"foo"`
=> nil
```

That's usually appropriate (I assert). But if you want the value to be odd *only if* it's an integer, you can use the [`implies`](http://marick.github.io/structural-typing/structural-typing.preds.html#var-implies) predicate:

```clojure
user=> (type! :OddInt (preds/implies integer? odd?))
user=> (built-like :OddInt 3)
3
user=> (built-like :OddInt 4)
Value should be `odd?`; it is `4`
nil
user=> (built-like :OddInt "hi")
"hi"
```

As with logical implication, if the first predicate is false, the second is irrelevant.

Perhaps the most common use of `implies` is to say "if one key
exists in a map, another must also exist". 

That can be written like this:

----------- start with `contains?` version, then switch to :a?

```clojure
user=> (type! :X (preds/implies :a (requires :b)))
user=> (built-like :X {:a 1, :b 2})
=> {:a 1, :b 2}
user=> (built-like :X {:a 1})
:b must exist and be non-nil
=> nil
```

Two things to note about that:

1. The first argument to `implies` is not treated as a check-pred. It does not ignore `nil`, and exceptions it throws are not treated as `false`.
2. The second argument is a single value you might pass to `type!` - it is one bit of a condensed type description.

Second can be expanded by `all-of`.

Abbreviation for the common case.



============================




Because of that,
there's a special shorthand:

```clojure
user=> (type! :X (preds/implies :a :b))
user=> (built-like :X {:a 1, :b 2})
=> {:a 1, :b 2}
user=> (built-like :X {:a 1})
:b must exist and be non-nil
=> nil
```

That type description can be more verbosely written like this:

```clojure
user=> (type! :X (preds/implies :a :b))
```




The previous example allows a single keyword to stand in for a `requires`
condensed type description like `(requires :a)`. For more complex cases,
you need a proper condensed description. In the following, if `:a`'s value is
missing or nil, keys `:b`, `:c`, and `:d` are required:

       (type! :X (pred/implies (comp nil :a) (requires :b :c :d)))

   Note that the `if-part` is treated the same was as elsewhere: 

   There can be more than one if/then pair. The following describes what
      must be true of a negative value (it must also be even). But it also
      allows for a string (which must be empty):
   
       (type! :Sep {:a (pred/implies neg? even?                   
                                     string? empty?)})

       user=> (built-like :Sep {:a 1}) ; Neither `neg?` nor `string?`
       => {:a 1}
       
       user=> (built-like :Sep {:a -1})
       :a should be `even?`; it is `-1`
       => nil
       
       user=> (built-like :Sep {:a \"long\"}) ; String check fails
       :a should be `empty?`; it is `\"long\"`
       => nil

   For cases where you want more than one condensed type description in the
   `then-part`, use `all-of`:
    
       type! :X (pred/implies integer? (pred/all-of pos? odd? prime?))
   
   Note that, unlike most predicates in this namespace, 
   `implies` cannot be used as an ordinary predicate. It
   doesn't return a truthy/falsey value but rather a function that
   returns a function.
;
