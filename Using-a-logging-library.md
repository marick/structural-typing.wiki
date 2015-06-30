(The examples below can be found in the [examples](https://github.com/marick/structural-typing/tree/master/examples) directory.)


This library's default behavior is to print explanations of type errors to standard output via `println`. That's pretty bare-bones. You may want to use a logging library of some sort. This page shows how to integrate [Timbre](https://github.com/ptaoussanis/timbre).

The `checked` function produces a collection of [oopsies](http://marick.github.io/structural-typing/structural-typing.oopsie.html). Each of them is about a particular predicate's reason for returning a falsey value. That collection is passed to a *error handler* that converts the oopsies into [explanations](http://marick.github.io/structural-typing/structural-typing.api.defaults.html#var-default-predicate-explainer) and then does something with them. 

You override the [default error handler](http://marick.github.io/structural-typing/structural-typing.api.defaults.html#var-throwing-error-handler) with either [structural-typing.global-type/on-error!](http://marick.github.io/structural-typing/structural-typing.global-type.html#var-on-error.21) or [structural-typing.type/replace-error-handler](http://marick.github.io/structural-typing/structural-typing.type.html#var-replace-error-handler). 

Using the [[recommended setup]], `println` can be replaced with Timbre's `error` like this:

```clojure
(ns my.types
  (:require [structural-typing.type :as type]
            [structural-typing.api.custom :as custom]
            [taoensso.timbre :as timbre])
  (:use [structural-typing.type :exclude [checked]]))


(def type-repo
  (-> empty-type-repo
      ...
      (replace-error-handler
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

-----------------

When I look at logs, I like to see both the entire value that provoked the error and a stack trace that tells me where in the code it happened. To satisfy me, we'll do the following for any type-check failure:

* Print the original value at the info level.
* Print each explanation, also at the info level.
* Print the stack trace at the error level (which my own variant of Timbre's `error` does automatically).

The code looks like this:

```clojure
(timbre/set-level! :info)

(defn error-explainer [oopsies]
  (log/info "While checking this:")
  ;; `trimr` gets rid of the trailing newline `pprint` adds.
  (log/info (str/trimr (with-out-str (pprint (:whole-value (first oopsies))))))
  (doseq [e (custom/explanations oopsies)] (log/info e))
  (log/error "Boundary type check failed"))

(def type-repo
  (-> empty-type-repo
      ...
      (replace-error-handler error-explainer)))

```

Notice that every one of the oopsies has the `:whole-value` of the original candidate value. (The error handler will never be called unless there's at least one oopsie.)

Notice also that [explanations](http://marick.github.io/structural-typing/structural-typing.api.custom.html#var-explanations) will produces the text appropriate to each oopsie's predicate. 

The result of the above is this:

```clojure
user=> (type/checked :Point {:x "1"})
15-Jun-29 12:51:18 busted-2.local INFO [timbre-define-2] - While checking this:
15-Jun-29 12:51:18 busted-2.local INFO [timbre-define-2] - {:x "1"}
15-Jun-29 12:51:18 busted-2.local INFO [timbre-define-2] - :x should be `integer?`; it is `"1"`
15-Jun-29 12:51:18 busted-2.local INFO [timbre-define-2] - :y must exist and be non-nil
15-Jun-29 12:51:18 busted-2.local ERROR [timbre-define-2] - Boundary type check failed
[stack trace omitted]
```