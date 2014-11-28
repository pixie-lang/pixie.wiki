# Intro

Below are a series of examples (that may or may not run in pixie) that demonstrate how various common tasks are achieved via the pixie effect system. 

## Namespaces
There is a global namespace handler in the callstack at all times. This handler is recursive and handles namespace operations. A simple version of this can be seen as follows


```clojure

(defeffect Declare [ns name val])
(defeffect Resolve [ns name])
(defeffect GetState [])

(defn declare [ns name val]
  (raise (->Declare ns name val)))

(defn resolve [ns name]
  (raise (->Resolve ns name)))

(defn get-state []
  (raise (->GetState)))

(defn handle-namespaces [env]
  (fn self [effect]
    (case (type effect)
      Declare (let [new-env (assoc-in env [(:ns effect) (:name effect)] (:val effect))]
                (handle-with (handle-namespaces new-env)
                             ((:k effect) nil)))
      Resolve (let [val (get-in [(:ns effect) (:name effect)])]
                (handle-with self ((:k effect) val)))
      GetState (handle-with self ((:k effect) env))))))
      
(defn example-fn []
  (declare :foo :bar 42)
  (println (resolve :foo :bar))
  (println (get-state)))

=> (handle-with (handle-namespaces env)
                example-fn)
42
{:foo {:bar 42}}

``` 

As you can see, this is somewhat like the state monad. You raise effects up the callstack until they hit a handler. That handler is handed the effect (that also contains the current continuation via the `:k` slot). Since Pixie implements TCO, the handler can simply call itself with the new state, thus remaining fully immutable, while still maintaining 