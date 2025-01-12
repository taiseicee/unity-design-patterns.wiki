# Description
A class that has a single unique instance that is accessible to clients through a global access point.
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
# Questions
1. Are SO Singletons innately thread locked (creation-wise) since it instantiates from the scriptable object?
2. Are generic singletons thread locked in terms of read/write?
