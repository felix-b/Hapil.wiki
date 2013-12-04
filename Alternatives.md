Here we compare **Happil** to other similar libraries which we had a chance to use:

* **Castle DynamicProxy** is an awesome library which provides an elegant, simple, and yet powerful way of decorating objects at runtime. Unfortunately, it is only good for the interception use case; implementing interfaces from scratch is not its home ground. Another concern is that it generates an invocation class for each member of each decorated type. In a large application, this can lead to generating tens of thousands of types - which is not really that lightweight.

* **RunSharp** is another great tool which allows creation of arbitrary dynamic types and code at run-time. It allows too much freedom though, which in the bottom line, makes it harder to implement either of our two use cases. With RunSharp, we feel it is too easy to make a mistake and generate an incorrect program. This library also has stability issues, from our experience, and it also looks like it is not longer maintained.

* **FluentIL** is a cute library which wraps the Reflection.Emit API, and provides a more pleasant fluent one on top of it. It is too a low level for our use cases, though. 