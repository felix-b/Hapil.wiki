This section contains 2 examples, which briefly demonstrate most important features of Hapil.

**Example 1: Data Transfer Objects**

Let's say we want to declare our data transfer objects with interfaces, and let Hapil provide the implementations. This makes sense, for example, if we want to share DTO interfaces among different tiers of the application, when each tier has different (maybe even contradicting) requirements to DTO implementations.

Full example: [[Example 1: DTO]]

**Example 2: Authorization Aspect**

Another typical problem, which Hapil can easily solve, is handling of cross-cutting concerns with call interception. One example of such concern is authorization. User credentials attached to the current thread are checked against requirements of the method being called, and if the requirements are not satisfied, an exception is thrown.

Full example: [[Example2: Aspect]]
