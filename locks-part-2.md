# Locks Part 2

Continuing on from last time, we need to find a way to make sure that our threads doesn't waste time spinning in a while loop while waiting for the lock to be unlocked. We need a solution that avoids spinning.

**NO MORE SPIN LOCKS**