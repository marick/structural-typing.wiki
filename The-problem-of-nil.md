`nil` presents two problems: what should happen when `built-like` encounters `nil` when descending a path? And how should [[checkers]] behave when they encounter nils?

### Checkers and `nil`

**Checkers, *including `exactly`*, are not applied to `nil` values**

Crazy, you say? Read on.

Ideally, "a structure with a leaf value `nil`" would be a different thing than "a structure truncated so that there is no leaf value". However, Clojure readily converts from missing to `nil`. For example, extracting values from a map does that:

```clojure
user=> (map :a [{:a 1} {:a nil} {}])
(1 nil nil)
```

Once that `map` is called, there's no longer a way to distinguish beween `nil` gotten for one reason and `nil` gotten for another. 

Because Clojure makes it easy to inadvertently convert from "missing" to `nil`, and because this library is intended to help you check partial data structures as they're being constructed, it seems that the least surprising thing to do is treat `nil` as a synonym for "missing". Consider what this means for this use of `built-like`:

```clojure
(built-like {[ALL :a] even?} [1 nil nil])
```

It seems you should get two error messages, since `nil` is not even. But wait: what if the sequence being checked came from the previous use of `map`? In that case, the second `nil` comes from a leaf that - perhaps - hasn't been added to the structure yet. We don't want to complain that it's not even just because it isn't *yet* even. 

For that reason, checkers are not applied to `nil` values. 

What are the ramifications of this?

First, consider this:

```clojure
(built-like string? nil)
```

... which is a shorthand for this:

```clojure
(built-like {[] [string?]} nil)
```

By the above rule, `string?` is not applied, and there is no error. That's somewhat troublesome, but not unreasonable:

* Lots of languages - Java, for example - consider `nil` a valid value of every type.

* Other languages, like [Kotlin](https://kotlinlang.org/docs/reference/null-safety.html), let you declare whether you want to allow a `nil` string or not. This library does, too:

    ```clojure
    user=> (built-like {[] [string? reject-nil]} nil)
    The whole value should not be `nil`
    => nil

    user=> (type! :String! string? reject-nil)
    user=> (built-like :String! nil)
    The whole value should not be `nil`
    => nil
    ```

Okay. But remember that a checker can be checking for a literal value:

```clojure
user=> (built-like {:a (pred/exactly 5)} {:a 6})
:a should be exactly `5`; it is `6`
=> nil
```

So what about *this*?

```clojure
user=> (built-like {:a (pred/exactly 5)} {:a nil})
{:a nil}
```

`nil` is *exactly five*? That seems awfully dubious. But remember, we're allowing that the `nil` might mean "missing".

I can't pretend don't find all this troubling, but I don't have a better solution.

## Path traversal and `nil` (without `reject-nil`)

The different path elements behave roughly like their clojure equivalents. While each path element's mechanism is slightly different, the effective result is that a path element encountering `nil` will produce zero or more `nil`, with the result that no checker is applied to any leaf value.

The case of predicates in the path deserves a little more elaboration. Consider this:

```clojure
(built-like {[ALL even?]  neg?} [nil 11 44])
```

When applied to `nil`, `even?` will throw an exception. That's treated as `false`. As a result, `neg?` only checks the value `44`:

```clojure
[2] should be `neg?`; it is `44`
```

## The effect of `reject-nil`

