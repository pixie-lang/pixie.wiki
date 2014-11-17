Stacklets are a way of creating small coroutines in pixie. These coroutines act like lightweight threads, and allow for fast switching between threads. They can also be used for inversion of control of transducers (see the implementation of `pixie.stdlib.sequence` for an example)

Create a stackless with `create-stacklet`:

    (let [s (create-stacklet (fn [h]
                              (h 1)
                              (h 2)
                              (h 3)))]
      (print (s 0))
      (print (s 1))
      (print (s 2)))

   

This is an example of a simple generator stacklet. The function handed to `create-stacklet` receives a stacklet of the caller. The return value of `create-stacklet` is a handle to the stacklet created. Calling `s` jumps into the body of the function. Inside the function, calling `h` jumps back out and prints `1`. This continues on until all the values have printed. Currently, if a call is made after a stacklet has finished, a segmentation fault will occur. Once we get proper error handling an exception will be raised in the caller to the stacklet. 

As an example, stacklets can be used for inverting a transducer into a lazy-seq:

    (def stacklet->lazy-seq
      (fn [f]
        (let [val (f nil)]
          (if (identical? val :end)
            nil
            (cons val (lazy-seq* (fn [] (stacklet->lazy-seq f))))))))
    
    (def sequence
      (fn
        ([data]
           (let [f (create-stacklet
                     (fn [h]
                       (reduce (fn ([h item] (h item) h)) h data)
                       (h :end)))]
              (stacklet->lazy-seq f)))
        ([xform data]
            (let [f (create-stacklet
                     (fn [h]
                       (transduce xform
                                  (fn ([] h)
                                    ([h item] (h item) h)
                                    ([h] (h :end)))
                                  data)))]
              (stacklet->lazy-seq f)))))