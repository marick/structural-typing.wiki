Consider this type definition:

```clojure
(type! :Patient 
       {:name  (includes :Name)
        :next-appointment date-string?
                          ...})
```

Here are two perhaps-surprising facts:

1. Suppose that the definition of `:Name` does *not* include an `:honorific` field but the input data does. That is *not* an error: extra fields are ignored.

2. The structure need not contain a `:next-appointment` key. If it *is* present, though, `date-string?` must be true of it.

These two rules support **inexact data**:

**Primus:** Suppose a pipeline processes maps containing keys `:a` and `:b`. It adds (`assoc`) a key `:ab` that's derived from the value of `:a` and `:b` and also removes (`dissoc`) `:a` and `:b`. Should it be an error that this pipeline is given a map with value `:c`? I think, by default, the answer should be "no", so that's the default for this library.

If you don't like this behavior, you can define a type that insists on exactly and only one set of keys:

```
(type! :Name
       {[:name-strings ALL] string?
        :name-strings       [sequential? not-empty?]
        :part-count         integer?
        ...}
       (preds/exactly-keys :name-strings :part-count))             ; <<===
```

See also [[at-most-keys FIX LINK|link]]. It allows keys to be missing, but disallows extra keys.



**Secundus**: What if the purpose of the pipeline is, among other things, to add keys 

