`built-like` is the core function. 

#### Let's ignore type repos for the moment

A call to `built-like` takes a [condensed type description](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description) (such as `{:a even?}`) and a [whole value](https://github.com/marick/structural-typing/wiki/Glossary#whole-value) such as `{:a 3}`. 

The condensed type description is converted into a [canonical type description](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description). In this case, `{:a even?}` would be converted to `{[:a] [:even?]}`. The keys of the canonical type description are [paths](https://github.com/marick/structural-typing/wiki/Glossary#path). Its values are vectors of [checkers](https://github.com/marick/structural-typing/wiki/Glossary#checkers). 

`built-like` uses [Specter](https://github.com/nathanmarz/specter) to follow the paths into the whole value to find [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value). `{[:a] [:even?]}`, when applied to the whole value `{:a 3}`, would find a single leaf value: 3.

Meanwhile, the checkers have been "[lifted](https://github.com/marick/structural-typing/wiki/Glossary#lifted-predicate)" to slightly modify their behavior. The mechanics of lifting are not very important at this point. If you're curious:

* literal values are converted into functions. For example, `5` is converted into a call to `(structural-typing.preds/exactly 5)`, which returns a function that compares its single argument to 5
* functions have been modified so that 
     1. they ignore `nil` inputs, since by default we consider `nil` to represent an optional value that hasn't been supplied, and
     2. exceptions thrown during evaluation are converted to `false`.

The application of a type description to a whole value produces a list of [oopsies](https://github.com/marick/structural-typing/wiki/Glossary#oopsie). An oopsie is both a description of the leaf value (the leaf value, the whole value it was embedded in, and the path taken to reach it) and also a description of what was wrong with it (most notably an [explainer function](https://github.com/marick/structural-typing/wiki/Glossary#explainer-function) that takes the leaf-value part of the oopsie and produces text describing what it means for that particular leaf value to have failed the checker).

Once all the oopsies have been collected, `built-like` does one of two things: 

1. If there are no oopsies, the structure passes, and it is passed to a "success handler". The default success handler just returns the whole value. However, it can be customized to do something different. For example, someone who wanted to use an [Either monad](https://github.com/marick/structural-typing/wiki/Using-the-Either-monad) could wrap the successful result in a `Right`. 

2. If there are oopsies, they are passed to a "error handler". That handler calls each individual oopsie's explainer function and does something useful with the results. (By default: it prints them to standard ouput.)

#### How type repos fit in

It is called "in respect to" a particular type-repo, though that repo is often implicit. 

