## Mock

Mock objects in Mockito are entirely synthetic objects that are dynamically created to emulate the behavior of real objects.

## Spy Objects

Unlike mock objects, spy objects in Mockito are partially real objects that allow developers to retain the original behavior of the object while still providing the ability to customize certain aspects. 

## When to Use Mockito Mock?

Isolation of Dependencies

Simplifying Complex Dependencies

## When to Use Mockito Spy?

Integration Testing


## Differences
When Mockito creates a mock, it does so from the Class of a Type, not from an actual instance. The mock simply creates a bare-bones shell instance of the Class, entirely instrumented to track interactions with it.

On the other hand, the spy will wrap an existing instance. It will still behave in the same way as the normal instance; the only difference is that it will also be instrumented to track all the interactions with it.






































