#Conditional Variables

## Producer and Consumer Example

We need to have two different conditional variable: 
```C
struct cv *notFull, *notEmpty;
```
These are to control how much a producer can produce and how much a consumer can consume.

```C
Produce(itemType item) {
	lock_acquire(lock);
	// check if we can make anymore items
	while (count == N) {
		// if we can't, wait until notFull gets changed
		cv_wait(notFull, lock);
	}
	count = count + 1;
	// signal that notEmpty is true so that consumer now can consume
	cv_signal(notEmpty, lock);
	lock_release(lock);
}
````

Consumer is similar:
* we need to check for emptiness instead
* signal that notFull is true so that producers can produce