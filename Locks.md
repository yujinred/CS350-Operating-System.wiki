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


