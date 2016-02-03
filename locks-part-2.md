# Locks Part 2

Continuing on from last time, we need to find a way to make sure that our threads doesn't waste time spinning in a while loop while waiting for the lock to be unlocked. We need a solution that avoids spinning.

**NO MORE SPIN LOCKS**

How about instead of spinning endlessly, we give up the CPU time.

How is this implemented, here is an example

```C
while(TestAndSet(&lock->flag, 1) == 1) yield();
```
Thus if we fail the Test, this thread will just yield it's resources.
`yield()` is basically a way for a thread to de-schedule itself, change its _running state_ -> _ready state_.

There are however 2 problems to this solution:

1. We will still need to have tons of context switching
2. Starvation: one thread going in and out of the critical section without letting other threads enter

### Queues

To control starvation, we need to control which thread we feed time and CPU.
We need a queue to keep track of which threads are waiting to acquire the lock and a little more OS help.

We use the functions `park()` and `unpark(threadID)`, which puts a thread to sleep and wakes it up respectively.

It puts the caller to sleep if it tries to access a held lock and wakes it when the lock is freed.

Pair this idea up with a queue to determine who gets the lock next to prevent starvation.

We can also pair this with a spin-lock around the flag and queue manipulation, but it's ok because it doesn't spin too long due to our implementation.

# Back to Lock_Acquire

We need a way to checking who created the original lock and if the original caller is 


