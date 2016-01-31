For assignment 1 I need to implement locks for my Operating System.

**NOTE** I am given an implementation of semaphores. 

Let's look at how `sem_create(const char *name, int initial_count)` works
* It takes in a name
* and a counter

**NOTE** Locks do not take a counter, so we can ignore it for now.

Process:
* It creates a semaphore object
* Set the name of semaphore as the parameter `name`
* Create a wait channel with the name of the semaphore
* Initialize a spinlock
* Set the semaphore count as `initial_count`
* Return Semaphore

If we are to implement our lock this what this semaphore did. We should:
* Create a lock object
* Set the name of lock as the parameter `name`
* Create a wait channel with the name of the lock
* Initialize a spinlock
* Return lock

Now we created `lock_create` we still need to create 4 more function for our lock object:

1. `lock_destroy(struct lock *lock)`
2. `lock_acquire(struct lock *lock)`
3. `lock_release(struct lock *lock)`
4. `lock_do_i_hold(struct lock *lock)`

### Lock Destroy

For lock_destroy we see that the semaphore version:
* calls `spinlock-cleanup` and `wchan_destroy`

So we need to cleanup the spin lock and destroy the wait channel too, because we initialized them in our create function.

### Lock Acquire

Unfortunately we can't copy what semaphores did in our acquire function. 
We need to figure out what fundamentally means to acquire the lock.

How we use locks is to acquire the lock before we enter the critical section, then release the lock after we leave the critical section.

```C
// First assume we have created a lock called myLock
lock_acquire(myLock); // acquire the lock to stop other threads from entering this section
// critical section
lock_release(myLock); // release the lock to allow other threads to enter
```
We can see that this is similar to the semaphore implementation of `P()` with initial value of 1.
However, the difference between the semaphore and lock is that the lock must be released by the thread that acquire that lock. In other words, no other threads can release the lock for the one that acquired it.

# LONG ASIDE

We might need to understand what **test-and-set instruction** (atomic exchange).
We also don't want **spin waiting**: meaning that a thread spins in a while loop waiting until the lock has been unlocked.

What is test-and-set? Here is an example

```C
// set the old value to new and return the old value
int TestAndSet(int *old_ptr, int new) {
    int old = *old_ptr;
    *old_ptr = new;
    return old;
}
// Although this is what TestAndSet does, it is actually atomic
```
* This set of operations are performed atomically (It can't be interrupted)
* Enable you to "test" the old value
* While also "setting" the new value

With this we can do this!

```C
while(TestAndSet(&lock->flag, 1) == 1);
``` 
Because the test and Set actions are atomic, it ensure that only 1 thread holds the lock at any given time.
This is also what the Spin-lock implements.

There are three conditions that any locks must be met:
* Correctness
  * Does it provide mutual exclusion?
* Fairness
  * How fair is it to other waiting threads?
  * Can you guarantee that other threads can enter the critical section?
* Performance
  * How does it perform on a single processor or multiprocessors?

We have another way to get the lock. Which is called **Compare and Swap**.

```C
int CompareAndSwap(int *ptr, int expected, int new) {
    int actual = *ptr;
    if (actual == expected) {
        *ptr = new;
    }
    return actual;
}
```

It's implementation is similar to test-and-set.

```C
while(CompareAndSwap(&lock->flag, 0, 1) == 1);
``` 
## Load-Linked and Store-Conditional

So what does these two have to do with building a lock? Well, they are crucial to our process of building a lock.

What **Load-Linked** basically does is to fetch a value from memory and place it in a register.

What **Store-conditional** does is check if there is any intervening stores to this address. 
* If there is none
  * Then return 1 and update the value of the address
* If there is intervening stores
  * Then return 0 and do nothing

To use these new functions, we can use Load-Linked to check if someone else has the lock. Then after we get past load-linked, we can set the value using store-conditional. 

The key difference between previous locks we implemented (maybe other than the test-and-set or compare-and-swap) is the fact that even if both threads went through the check and got interrupted; we can still make sure they don't both update flag at the same time!

## Fetch-and-Add

The last one of our hardware primitives is **fetch and add**. It atomically returns the old value while incrementing it.

```C
int FetchAndAdd(int *ptr) {
    int old = *ptr;
    *ptr = old + 1;
    return old;
}
```

This is used in Ticket Lock. Basically, every lock is given a ticket on when is their turn. And When the turn number reaches your ticket number you get to go on the critical section. This makes sure that everyone gets a fair share of the CS.

The problem with all these locks is that it all wastes time spinning on the CPU. We need to find a more efficient solution,
so let's go to part 2.

[[part 2|locks part 2]]