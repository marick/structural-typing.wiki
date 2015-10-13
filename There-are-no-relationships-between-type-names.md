A type's name is only used to look up its [canonical description](https://github.com/marick/structural-typing/wiki/Glossary#canonical-type-description) in a [type-repo](https://github.com/marick/structural-typing/wiki/Glossary#type-repo). Two different names can be the same type:

```clojure
(type! :Point (requires :x :y))
(type! :Dot (requires :x :y))
```

Similarly, there's no difference between including a type and spelling it out explicitly. Therefore, the following types are the same:

```clojure
(type! :Arrow {(each-of :head :tail) (includes :Point)})
(type! :Arrow {(each-of :head :tail) {:x required-path, :y required-path}})
```

Moreover, the name of the included type is immediately forgotten. If, after the above, you redefined `:Point`, `:Arrow` would *not* be affected.