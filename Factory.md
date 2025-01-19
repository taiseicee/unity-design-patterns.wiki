# Description
Central access point for creating items.
The factory pattern is useful for when
* Your class can't specify the objects upon creation
* Your class needs its subclasses to determine the object to create
* You need a common method for instantiation

# Pros
* No more overhead; objects are returned through the factory class
* Object classes are no longer bound to the client

# Cons
* Hard to scale with more products
* Factory method is not the abstract factory method

# Structure Variations
## Abstract/Concrete parallel factory
Allows you to customize each item. Doesn't scale well. Examples: Level Difficulty, Item Ranks.

## Concrete-only factory
Better for scaling. Can create child factories for more specific variations.

## Parameterized factory
Best for scaling. 

# Questions
- If the prototype pattern exists, why use the factory pattern?

The factory pattern has centralized object creation logic which reduces coupling between clients and concrete implementations. This quality allows it to easily be updated and extended as the project evolves. Additionally, the initialization logic is used which might be better than the copy logic especially if each object differs greatly.

