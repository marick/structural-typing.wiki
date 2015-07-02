(The examples below can be found in the [examples](https://github.com/marick/structural-typing/tree/master/examples) directory.)

Instead of reporting errors to some out-of-band stream and using a `nil` return value to short-circuit further computation, you might want to use an [Either monad](https://github.com/blancas/morph/wiki/Error-Handling-with-Either) to pass error explanations upstream. You do this by providing different functions to handle the success and error cases. 

Here's a simple example, using the [[recommended setup]]:

```clojure
(ns my.types
  (:require [structural-typing.type :as type]
            [structural-typing.api.custom :as custom]
            [blancas.morph.monads :as m])
  (:use [structural-typing.type :exclude [checked]]))

(def type-repo
  (-> empty-type-repo
      ...
      (replace-success-handler m/right)
      (replace-error-handler 
        (custom/mkfn:apply-to-explanation-collection m/left))))

```

Now `checked` applied to a valid candidate will no longer return it. Instead, it will "wrap" that value in a `Right` type. 

The case of a type failure is a little more complicated. The `checked` function produces a collection of [oopsies](http://marick.github.io/structural-typing/structural-typing.oopsie.html). Each of them is about a particular predicate's reason for returning a falsey value. The code above converts the collection of oopsies into a collection of [explanations](http://marick.github.io/structural-typing/structural-typing.api.defaults.html#var-default-predicate-explainer) and then wraps them in a Left. 

```clojure
user=> (require '[my.types :as type])
user=> (type/checked :Point {:x 1, :y 2})
Right {:y 2, :x 1}
user=> (type/checked :Point {:x "1"})
Left (:x should be `integer?`; it is `1` :y must exist and be non-nil)
```

That's all there is to it.

-----------

Except... Consider the following code, which strips out the `Left` values for some end-of-computation reporting:

```clojure
user=> (def result (map #(type/checked :Point %)
                    [{:x 1} {:y 2} {:x 1 :y 2} {:x 1 :y 2 :color "red"} {:x "1"}]))
user=> (map pprint (m/lefts result))
(":y must exist and be non-nil")
(":x must exist and be non-nil")
(":x should be `integer?`; it is `\"1\"`"
 ":y must exist and be non-nil")
(nil nil nil)
```

That's annoying because we've lost track of which of the original hashmaps were invalid. We'd rather that the original value were included in the `Left`. That's done like this:

```clojure
(defn add-whole-value [oopsies]
  (cons (:whole-value (first oopsies))
        (custom/explanations oopsies)))

(def type-repo (-> empty-type-repo
                   ...
                   (replace-error-handler (comp m/left add-whole-value))
                   (replace-success-handler m/right)))
```
Since each oopsie contains the original `:whole-value`, and since the error handler is only called when there's more than one oopsie, that code works:

```clojure
user=> (def result (map #(type/checked :Point %)
                    [{:x 1} {:y 2} {:x 1 :y 2} {:x 1 :y 2 :color "red"} {:x "1"}]))
user=> (map pprint (m/lefts result))
({:x 1} ":y must exist and be non-nil")
({:y 2} ":x must exist and be non-nil")
({:x "1"}
 ":x should be `integer?`; it is `\"1\"`"
 ":y must exist and be non-nil")
(nil nil nil)
