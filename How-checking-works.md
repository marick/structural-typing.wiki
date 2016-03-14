`built-like` is the core function. Let's ignore type repos for the moment.

A call to `built-like` takes a [condensed type description](https://github.com/marick/structural-typing/wiki/Glossary#condensed-type-description) (such as `{:a even?}`) and a [whole value](https://github.com/marick/structural-typing/wiki/Glossary#whole-value). 

The condensed type description is converted into a [canonical type description](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description). In this case, `{:a even?}` would be converted to `{[:a] [:even?]}`.

The canonical type description is a map. The keys of the map are [paths](https://github.com/marick/structural-typing/wiki/Glossary#path). The values are [checkers](https://github.com/marick/structural-typing/wiki/Glossary#checkers). 

`built-like` uses [Specter](https://github.com/nathanmarz/specter) to follow the paths into the whole value to find [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value). The previous canonical type description, when applied to the whole value `{:a 3}`, would find a single leaf value: 3.

Meanwhile, the checkers have been "[lifted](https://github.com/marick/structural-typing/wiki/Glossary#lifted-predicate)" to slightly modify their behavior. The mechanics of lifting are not very important at this point. If you're curious:

* literal values are converted into functions. For example, `5` is converted into a call to `(structural-typing.preds/exactly 5)`, which returns a function that compares its single argument to 5
* functions have been modified so that 
     1. they ignore `nil` inputs, since by default we consider `nil` to represent an optional value that hasn't been supplied, and
     2. exceptions thrown during evaluation are converted to `false`.



It is called "in respect to" a particular type-repo, though that repo is often implicit. 

