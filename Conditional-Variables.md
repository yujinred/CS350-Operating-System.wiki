#Conditional Variables

## Producer and Consumer Example

We need to have two different conditional variable: 
```C
struct cv *notFull, *notEmpty;
```
These are to control how much a producer can produce and how much a consumer can consume.
