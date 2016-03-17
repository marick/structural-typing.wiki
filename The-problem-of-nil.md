`nil` presents two problems: what should happen when `built-like` encounters `nil` when descending a path? And how should [[checkers]] behave when they encounter nils?

### A general rule

**Checkers, *including literals*, are not applied to `nil` values**

Crazy, you say? Read on.

Ideally, "a structure with a leaf value `nil`" would be a different thing than "a structure truncated so that there is no leaf value". However, Clojure readily converts from missing to `nil`. For example, extracting values from a map does that:

```clojure
user=> (map :a [{:a 1} {:a nil} {}])
(1 nil nil)
```

Once that `map` is called, there's no longer a way to distinguish beween `nil` gotten for one reason and `nil` gotten for another. 

Because Clojure makes it easy to inadvertently convert from "missing" to `nil`, and because this library is intended to help the checking of partial data structures as they're being completed, it seems that the least surprising thing to do is treat `nil` as a synonym for "missing". Consider what this means for this use of `built-like`:

```clojure
(built-like {[ALL :a] even?} [1 nil nil])
```

It seems you should get two error messages, since `nil` is not even. But wait: what if the structure being checked came from the previous use of `map`. In that case, the second `nil` comes from a leaf that - perhaps - hasn't been added to the structure yet. We don't want to complain that it's not even just because it isn't *yet* even. 

For that reason, *checkers are not applied to `nil` values*. 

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

* Other languages, like [Kotlin](https://kotlinlang.org/docs/reference/null-safety.html) let you declare whether you want to allow a `nil` string or not. This library does, too:

    ```clojure
    user=> (built-like {[] [string? reject-nil]} nil)
    The whole value should not be `nil`
    => nil

    user=> (built-like [string? reject-nil] nil)
    The whole value should not be `nil`
    => nil

    user=> (type! :String! string? reject-nil)
    user=> (built-like :String! nil)
    The whole value should not be `nil`
    => nil
    ```

Okay. But remember that checkers can also be literal values:

```clojure
user=> (built-like {:a 5} {:a 6})
:a should be exactly `5`; it is `6`
=> nil
```

So what about *this*?

```clojure
user=> (built-like {:a 5} {:a nil})
{:a nil}
```

`nil` is *five*? That seems awfully dubious. But remember, we're allowing that the `nil` might mean "missing".

I can't pretend don't find all this troubling, but I don't have a better solution.


# STOPPED

### Descending

By default, `built-like` follows Clojure's lead:

**ALL** treats `nil` as, for example, `map` does:

```clojure
user=> (map inc nil)
()
```

`nil` is treated as an empty array. (The result is that there are no elements to be presented to checkers.)

An **integer** applied to `nil` behaves as `nth` does:

```clojure
user=> (nth nil 2)
nil
```

What if the sequence is too short to have an element with that index. Clojure is somewhat inconsistent here. For example, `(nth [0] 1)` throws an exception, but `(second [0])` returns `nil`. `built-like` will also return `nil`.




### Checking