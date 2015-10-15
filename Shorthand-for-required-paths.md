As described in [an earlier part of this documentation](https://github.com/marick/structural-typing/wiki/Incomplete-Structures#a-first-possibly-surprising-fact), a missing substructure is not automatically a type error. There are several ways to insist that substructures be present. I refer you to the "what to do about it" section of the previous link for a description. To perhaps save you a click, here are examples and links to the API:

* [required-path](http://marick.github.io/structural-typing/structural-typing.type.html#var-required-path)
    
    ```clojure
    (type! :X {:x            [required-path integer?]
               [:a ALL :b]   required-path})
    ```
* [requires](http://marick.github.io/structural-typing/structural-typing.type.html#var-requires)
   
    ```clojure
    (type! :X (requires :x [:a ALL :b]))
    ```

* [requires-mentioned-paths](http://marick.github.io/structural-typing/structural-typing.type.html#var-requires-mentioned-paths)

    ```clojure
    (type! :X (requires-mentioned-paths (includes :Point)
                                        (includes :Colorful)
                                        {:description string?}))
    ```

Next: [[Checking structures without naming types]]