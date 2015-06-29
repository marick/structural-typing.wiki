This library's default behavior is to print explanations of type errors to standard output via `println`. That's pretty bare-bones. You may want to use a logging library of some sort. This page shows how to integrate [Timbre](https://github.com/ptaoussanis/timbre).

The `checked` function produces a collection of [oopsies](http://marick.github.io/structural-typing/structural-typing.oopsie.html). Each of them is about a particular predicate's reason for returning a falsey value. That collection is passed to a *error handler* that converts the oopsies into [explanations](http://marick.github.io/structural-typing/structural-typing.api.defaults.html#var-default-predicate-explainer) and then does something with them. 

You override the [default error handler](http://marick.github.io/structural-typing/structural-typing.api.defaults.html#var-throwing-error-handler) with either [structural-typing.global-type/on-error!](http://marick.github.io/structural-typing/structural-typing.global-type.html#var-on-error.21) or [structural-typing.type/replace-error-handler](http://marick.github.io/structural-typing/structural-typing.type.html#var-replace-error-handler). 

Using the [[recommended setup]], `println` can be replaced with Timbre's `error` like this:

```clojure
(ns my.types
  (:require [structural-typing.type :as type]
            [structural-typing.api.custom :as custom]
            [taoensso.timbre :as timbre]))

(def type-repo
  (-> type/empty-type-repo
      ...
      (type/replace-error-handler
       (custom/mkfn:apply-to-each-explanation #(timbre/error %)))))
```

(`error` is wrapped in a function because it's actually a macro, and I was too lazy to find out what function its expansion eventually calls.)

That having been done, you get errors with more detail:

```clojure
user=> (require '[my.types :as type])
user=> (type/checked :Point {:x "1"})
15-Jun-29 12:38:01 busted-2.local ERROR [timbre-define-1] - :x should be `integer?`; it is `"1"`
15-Jun-29 12:38:01 busted-2.local ERROR [timbre-define-1] - :y must exist and be non-nil
nil
```

Notice that the return value is still `nil`, which [mkfn:apply-to-each-explanation](http://marick.github.io/structural-typing/structural-typing.api.custom.html#var-mkfn.3Aapply-to-each-explanation) guarantees.

