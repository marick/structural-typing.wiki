In a path, `ALL` identifies all elements of a collection. A path containing `ALL` can therefore lead to many individual [leaf values](https://github.com/marick/structural-typing/wiki/Glossary#leaf-value). `built-like` will check each of them separately.

The following paths will all produce leaf values `0`, `1`, and `2` when applied to the given whole values. 

```clojure
[ALL]             ; applied to `[0, 1, 2]`
[:a ALL]          ; applied to `{:a [0 1 2]}`
[:a ALL :b]       ; applied to `{:a [{:b 0} {:b 1} {:b 2}]}`
[ALL ALL]         ; applied to [ [0] [1 2] ]
```

Note in the last case that there's no assumption about the arity of the vectors. In fact, the outer vector could contain empty vectors, which would be ignored:

```clojure
[ALL ALL]         ; applied to [ [0] [] [] [1 2] ]
```

Next: [[Explicitly branching paths]]