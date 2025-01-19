# Description
A class that has a single unique instance that is accessible to clients through a global access point.

[Annotated Code](https://docs.google.com/document/d/1MzH_frPzWwn7WtJKMRB2FQ0XVdAlJ-bkTbbK1WKLi3Q/edit?tab=t.0)

# Pros
- Saves resources since there is only one instance
- Saves resources as the instance only gets created when needed
# Cons
- Increases coupling between classes
- Unit testing becomes difficult when everything depends on the singleton
# Neutral
- Global access
    - Easy to access data
    - Hard to debug (ie. what client is modifying data)
- Global state has issues with concurrency
    - Used by any thread hence synchronization errors, deadlocks, and race conditions
    - Easy to set up concurrency

# Structure Variations
## Standard Singleton
Easiest to create.

## Generic Singleton
Can create multiple singletons quickly. 

## Scriptable Object Singleton
Easier to debug.

# Questions
1. Are SO Singletons innately thread locked (creation-wise) since it instantiates from the scriptable object?
2. Are generic singletons thread locked in terms of read/write?
