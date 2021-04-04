The Java garbage collection works the other way round, as you might think, meaning it is not looking for garbage, but looking for valuable objects. The garbage collector first marks the objects that cannot be deleted and then deletes them in a second step. Objects that are accessible through references stored in the stack should not be deleted. So what are the typical sources of a memory leak?

## Not removing obsolete object references
Objects referenced by static member variables are never released. It is dangerous to store references in an array (e.g., Object []) and handle the size of the array ourselves, so care must be taken to reset references that are no longer used.

## Not closing file streams
Not closing file streams may cause memory leaks as well. Always use the try-with-resource pattern when dealing with streams!

## Cache implementations
In the case of possible cache implementations, care must be taken to delete references to objects that are no longer needed.

## Observer pattern
In the event of a possible Observer pattern, care must be taken to ensure that the terminating objects deregister itself, otherwise they will also result in a memory leak.