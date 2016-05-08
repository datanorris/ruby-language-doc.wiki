Ruby offers a number of options for multi-threaded code - Threads, Fibers and Continuations. Note however, there is no support for parallelism - MRI Ruby will only do one thing at a time.

# Threads

Ruby's Threads are its richest form of multithreading, and work as follows:
 - They implement cooperative multi-threading - only one thread runs at a time, and it runs until it voluntarily yields its control and another thread begins to run.
 - Thread yielding is controlled primarily by the Ruby VM, not by the application (although applications can explicitly invoke a Thread yield). The Ruby VM yields according to a set of rules designed to mimic preemptive multitasking (i.e. Threads will try to share CPU equally between themselves in small slices), but to be slightly coarse-grained in terms of which points of code are eligible for a Thread yield (this design is probably intended to be resilient against typical race condition scenarios).
 - They can invoke blocking calls (e.g. Mutex locks, Thread joins, I/O operations, sleep), and while they are blocked they relinquish control to other threads

Ruby Threads will yield control either when they are directed to by application code, or when their timeslice expires at one of the following code points:
- Method calls - either immediately before (ruby methods) or after (C methods) all method calls, although the Ruby VM will by default optimize away many method calls unless they are overridden (such as arithmetic operators on numeric values)
- Ruby method exits
- Jump instructions - when the Thread is required to jump to a different part of its bytecode e.g. due to a conditional or loop or control transfer expressions
- Control transfer expressions
- After a fiber switch (to throw any exception from dead fiber)
- Before (except sleep) and after blocking
- Some random rb_thread_check_ints() incl. jumps and repeats in regex
- After voluntary yield & reclaim (rb_thread_schedule())

At these points the thread can
- run signal handlers (if main thread)
- run finalizers (if a gc running on this thread requested it)
- throw a passed-in exception or kill signal

Ruby Threads have these properties because their underlying implementation is with native OS threads which acquire a mutex-like object called the Global VM Lock (GVL) before they do any work (so only one Thread runs at a time), and which voluntarily release the GVL when their timeslice is expired at certain code points, when application code directs them to, or when they enter into a blocking operation.

Interrupts (wakeup, signal, throw exception)
Deadlocks
Killing
Blocking and wakeup, wakeup atomicity
Main thread
Yield scenarios & yield atomicity

# Fibers

# Continuations

# Mutexes
