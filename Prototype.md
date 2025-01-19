# Description
A spawn point for varied enemies. A pattern used when...
- A system that needs to be independent on how an object is created, composed, and represented.
- The objects you're creating need to be specified at runtime
- You want to avoid parallel class hierarchies of factories and objects
- You want to specify the kind of objects you're creating by defining a prototypical instance and copying it

Note that a...
- shallow clone is when references to fields are cloned
- deep clone is when new references are created for fields
If using the former, then a change to one of the objects will result in a change to the others.

# Pros
- Innate initialization and memory management
- Easy adding/deleting prototypical objects at runtime
- Ability to change values/structures from same prototypical objects
- Safer self-duplication

# Cons
- The internal structure of the prototypical object may not support cloning
- Destroying prototypical objects before cloning will not increase memory efficiency
    - this workflow is common with object pooling and can result in race conditions

# Structure Variations
## Prefab Cloner
Default cloner for unity.

## Generic Cloner
Is better at scaling.

# Questions
- If the factory pattern exists, why use the prototype pattern?

The prototype pattern is less resource intensive when it comes to generating objects because it skips the need for setup. Additionally, the prototype pattern is better in the case where each object varies only slightly or has no variation at all.

- If the factory pattern exists, what is the point of the Prototype pattern with a deep copy?

The prototype pattern can eliminate the need to manually re-initialize deeply nested structures by doing a copy instead. Meaning it will be faster than recreating objects if the original object has undergone significant computation to reach its state.