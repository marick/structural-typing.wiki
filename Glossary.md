**[condensed type description](#condensed-type-description)**:

**[canonical type description](#)**:

**[check-preds](#)**: 

**[leaf value](#)**:

**[lifted predicate](#)**:

**[oopsie](#oopsie)**

**[path](#)**: 

**[pipeline](#pipeline)**: A series of functions that transforms one *whole value* into another. A pipeline may be a simple function built out of threading operators, like `(-> wv step1 step2 step3)`, or it may describe the behavior of an entire service. In either case, it can be useful to check the whole value at the beginning of the pipeline (to protect against bad input), at the end (to detect bugs), and at intermediate steps (for concise documentation of what the step produces).

**[type-repo](#type-repo)**: A type repo holds a map from the name of a type (keywords or strings) to a function that checks it. It also holds configuration info like how type errors should be handled. There is a predefined global type repo that is manipulated with [type!](http://marick.github.io/structural-typing/structural-typing.global-type.html#var-type.21). For production use, you'll probably thread the [empty-type-repo](http://marick.github.io/structural-typing/structural-typing.type.html#var-empty-type-repo) through a series of calls to [named](http://marick.github.io/structural-typing/structural-typing.type.html#var-named).  

**[whole value](#)**:

