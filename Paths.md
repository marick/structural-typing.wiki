A path identifies zero or more substructures within a [whole value](https://github.com/marick/structural-typing/wiki/Glossary#whole-value). A path is a vector. If it contains a single element, the surrounding vector can be omitted. Here are simple paths:

```clojure
[:a :b :c]  ; identifies `3` in `{:a {:b {:c 3}}}`
[:a]        ; identifies `{:b 1}` in `{:a {:b 1}}`
:a          ; the same as `[:a]`

[:a 1 :b]   ; identifies `888` in `{:a [{:b 0} {:b 888}]}`]
[1]         ; identifies `11` in `[10 11 12 13]`
1           ; the same as `[1]`
```

In the examples, integers index into vectors. Integers can be used with any collection, though they don't make sense for sets and maps.

### Display

When paths of these sort are displayed, they are shown in vector form, except that a keyword is displayed without the brackets.

```clojure
[1] should be `even?`; it is `3`
[:a :b] should be `even?`; it is `1`
:a should be `even?`; it is `1`
```

Next: [[ALL and RANGE]]