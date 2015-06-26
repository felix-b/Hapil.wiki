Hapil can help you:

* Simplify and reduce size of your code base
* Improve design of your solution by introducing elements of aspect-oriented programming
* Implement certain architectural decisions, which are not feasible without dynamic type generation
* Make your code more expressive and self-documenting

How this can be achieved? There are several ways.

* **Prefer Convention Over Implementation**. Whenever you identify a recurring implementation pattern for a certain sort of abstractions, you can capture such an implementation as a convention, only once. Then let Hapil create compiled implementations on the fly. This relieves you from implementing every new abstraction and maintaining all of the existing implementations, should a change in the pattern be needed.
