# Backstory

Originally Pixie was a rather simple experiment. Implement a rather feature complete lisp in RPython. Although Scheme had previously been implemented in RPython, a more Clojure-esque language that embraced immutability was yet to be attempted. And so Pixie was born. A lisp that took ideas from Clojure and implemented them on a custom runtime. 

However as time progressed it became apparent that RPython had much to offer. Some things such as RPython's auto-unboxing made certain operations quite fast. Many of these operations centered around performance gains of pushing immutability deeper into the VM. If the virtual machine was assured that a given object would never be modified, the object could be deconstructed, or perhaps never allocated at all. 

# Stacklets...and why we don't want them

Initally stacklets were added as a way to invert control of transducers. If something like a deep `yield` could be implemented, then a transducer could be turned into a iterator. But why stop there? Why not implement green threads. And if Pixie had green threads then why not integrate `libuv` at a low level at all. Since RPython currently mandates a GIL (or single threaded interpretation) then why not embrace that by making the interpreter single threaded, leveraging async IO? And this is where we hit a brick wall. The combination of stacklets, FFI, and libuv ended up being a bit more than fragile than desired. There had to be a better way. 

# ECLJ and Effects Systems

Thus the effects branch was born. Starting as proof-of-concept in a separate repo `https://github.com/pixie-lang/effect-system-poc`, and more or less a direct port of ECLJ `https://github.com/brandonbloom/eclj`, it was quickly evident that a immutable interpreter could, with proper tuning be as fast as a mutable one, at least once the JIT warmed up. 

This opens a whole new area of possibilities. If the Pixie interpreter were immutable and capable of expressing delimited continuations, then it would be possible to implement deep yield, green threads, and a host of other concepts with minimal effort. But this would require a re-write of Pixie. And that's where we are at now. 


# Goals of Pixie

So at this point it is important to take a step back and re-evaluate what Pixie aims to achieve. And that goal can be expressed as follows: "Implement a fast lisp on RPython that embraces immutability to the maximum extent, while still performing reasonably." 