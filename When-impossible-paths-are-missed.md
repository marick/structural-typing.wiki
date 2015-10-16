* It should be nonsensical to apply RANGE to a set or map, but...
    
    ```clojure
    user=> (type! :X (requires [(RANGE 1 2)]))
    #TypeRepo[:X]
    user=> (built-like :X #{1 2 3 4 5})
    #{1 4 3 2 5}
    ```

* Consider the following:
  ```clojure
  user=> (type! :X (requires [ALL ALL]))
  ```
  I think that means that a top level collection *must* have a collection inside it. However:

  ```clojure
  user=> (built-like :X [])
  []
  ```

#### Similar cases you can rely on

* The path `[ALL ALL]` will object to an impossible nested value:

  ```clojure
  user=> (built-like :X [1])
  [ALL ALL] is not a path into `[1]`
  => nil
  ```
