# Description
A pattern used when...
- A system that needs to be independent on how an object is created, composed, and represented.
- The objects you're creating need to be specified at runtime
- You want to avoid parallel class hierarchies of factories and objects
- You want to specify the kind of objects you're creating by defining a prototypical instance and copying it

# Pros
- Innate initialization and memory management
- Easy adding/deleting prototypical objects at runtime
- Ability to change values/structures from same prototypical objects
- Safer self-duplication

# Cons
- The internal structure of the prototypical object may not support cloning
- Destroying prototypical objects before cloning will not increase memory efficiency
    - this workflow is common with object pooling and can result in race conditions