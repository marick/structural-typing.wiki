I occasionally fool myself with expressions like this:

```clojure
user=> (built-like {[ALL ALL] [required-path integer?]} [])
[]
```

I'm thinking "I want a two-dimensional array with all-integer cells". `[]` seems wrong, since it's not a two-dimensional array.

The issue is that there is no such type as "two-dimensional array" in Clojure. Instead, there are vectors that contain *zero or more* other vectors. Under that interpretation, `[]` fits perfectly. The type description says "the argument must be a collection with zero or more elements; if there are any elements, they too must be collections. *Their* elements, if any, must be integers."

But try convincing my subconscious of that.

