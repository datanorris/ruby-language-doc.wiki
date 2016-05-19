Ruby offers a number of options for multi-threaded code - Threads, Fibers and Continuations. Note however, there is no support for parallelism - MRI Ruby will only do one thing at a time.

# Threads

Ruby's Threads are its richest form of multithreading, and work as follows:
 - They implement cooperative multi-threading - only one thread runs at a time, and it runs until it voluntarily yields its control and another thread begins to run.
 - Thread yielding is controlled primarily by the Ruby VM, not by the application. Threads will yield according to a set of rules which mimic preemptive multitasking (e.g. after their slice of time has expired).
 - They can invoke blocking calls, and other threads may run while a thread is blocked

In the underlying implementation, these properties are achieved because each Ruby thread is a native OS thread, but they all compete to acquire a global mutex-like object called the Global VM Lock (GVL) before they do any work (so only one Thread runs at a time), and then release the lock under certain circumstances to voluntarily yield control to another Thread.

## Thread lifecycle

A thread has a *program* which it begins executing when the thread is created, and when the program is completed the thread exits. A Ruby program always has at least 1 thread, which is the *main thread*, and its program is the main sourcefile. Other threads are created by application code with a designated block or Proc as their program.

For non-main threads, their block or Proc runs in a slightly altered execution context. For the purposes of the new thread it is allocated a new special variables region in its local variable context, but the closure on the other local variables is preserved.

When a thread other than the main thread completes, its completion status is made available to other application code:
- If the thread completes normally, the value of its program's statement block is available (through `Thread.value`)
- If the thread completes by raising an exception out of its program, any other thread that joins on it will have the exception raised out of the join method
- If the thread completes by raising an exception out of its program, for some types of exceptions the exception will also be thrown on the main thread (to be raised at the next interrupt point):
 - If the exception is a `SystemExit` exception
 - If the thread's or vm's *abort on exception* parameter is set
 - If the exception is a *fatal* exception, which is a special type of exception only raised internally by Ruby
- Control transfer instructions??

When the main thread completes (either normally or by throwing an exception), Ruby will begin exit processing, even if other threads are still running.

The main thread has another special property - signal handlers are always invoked on the main thread.

## Thread interrupt points

At frequent points in the execution of a Ruby thread, there will be an **interrupt point** in which the Thread can perform some out-of-band actions:
- It will yield control to another thread, if its timeslice has expired
- If the thread has been instructed to raise an exception (e.g. by another thread), it will do so
- If the thread has been killed, it will begin its kill processing
- If the thread is the **main thread**, it will run any signal handlers that are pending
- If the thread has been instructed to run finalizers, it will do so

**Interrupt points** occur at the following points:
- Method calls - either immediately before (ruby methods) or after (C methods) all method calls, although the Ruby VM will by default optimize away many method calls unless they are overridden (such as arithmetic operators on numeric values)
- Ruby method exits
- Jump instructions - when the Thread is required to jump to a different part of its bytecode e.g. due to a conditional or loop or control transfer expressions
- Control transfer expressions
- After a fiber switch (to throw any exception from dead fiber)
- Before (except sleep) and after blocking
- Some random rb_thread_check_ints() incl. jumps and repeats in regex
- After voluntary yield & reclaim (rb_thread_schedule())

, but to be slightly coarse-grained in terms of at which points of code a Thread may consider yielding. (this design is probably intended to be resilient against typical race condition scenarios).

## Thread yield

Threads will yield control to another thread:
- At interrupt points, if the thread's timeslice has expired. The timeslice is calculated based on the thread's priority setting.
- If instructed to do so by application code (e.g. by the `Thread.pass` method)
- If it is entering a blocking operation, including:
 - Locking on a Ruby Mutex object
 - Sleeping
 - Joining on another thread (i.e. waiting for it to complete execution)
 - File descriptor I/O operations such as file read/write, network read/write, joining on a process
 - Other blocking operations that may be implemented in the Ruby core or extension libraries

When a thread enters a blocking operation, it will do so atomically with releasing control to another thread. This means, in particular, that e.g. if the next thread to be scheduled sees that the thread is blocked and decides to wake it up, the thread is guaranteed to see the wakeup instruction.

## Inter-thread actions

A thread can influence the behaviour of other threads by:
- Raising an exception on another thread - the target thread will raise the exception at its next interrupt point
- Killing another thread - the target thread will begin kill processing at its next interrupt point
- Waking another thread from a block

Depending on the type of block, a thread can be woken up from it by:
 - For most (all?) block types, by raising an exception on the thread or killing the thread
 - For most (all?) block types, by issuing a wakeup instruction to the thread (e.g. Thread.wakeup)
 - When the main thread is in a block, it will be woken up to run a signal handler if one is pending, however if it's a Thread join, sleep, or Mutex lock it will resume the blocking operation afterwards

## Thread kill

A thread can be killed by application code. A killed thread will notice it has been killed at its next interrupt point, execute any *ensure* clauses that are applicable, and exit. Effectively, when at the interrupt point it raises a special type of exception that cannot be caught.


## Deadlocks



Signals
- run finalizers (if a gc running on this thread requested it)

# Fibers

# Continuations

# Mutexes
