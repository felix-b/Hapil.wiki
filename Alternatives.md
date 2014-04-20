Here **Happil** is compared to other similar libraries which I had a chance to use or review:

* [Castle DynamicProxy](#castle-dynamicproxy)
* RunSharp
* FluentIL
* TypePipe
* NAspect
* impromptu-interface
* LinFu.DynamicProxy

#### [Castle DynamicProxy](http://www.castleproject.org/projects/dynamicproxy)

##### Overview

An awesome library which provides an elegant, simple, and yet powerful way of decorating objects at runtime. 

##### Advantages over Happil

* Provides built-in integration with Windsor IoC Container

##### Disadvantages compared to Happil

* Convention over Implementation is not the home ground of Castle DynamicProxy. It is not for that. It can be stretched to something close to CoI, but the result is neither convenient nor performance-efficient.
* AOP interception works by generating a proxy, which connects number of statically compiled interceptor classes (which means, regular classes written in C# for example). This approach leaves no choice but to use  the Invocation Object pattern. This pattern introduces performance overhead, which may become unacceptable in throughput-intensive applications that heavily rely on AOP.
* As a mitigation to performance overhead of Invocation Object, the library generates a new invocation class for each decorated member of each decorated component. This ends up in very large number of dynamically generated types (simple example, 1000 types will be generated for 50 components having 20 members).

* [**RunSharp**](https://code.google.com/p/runsharp) is another great tool which allows creation of arbitrary dynamic types and code at run-time. It allows too much freedom though, which in the bottom line, makes it harder to implement either of our two use cases. With RunSharp, we feel it is too easy to make a mistake and generate an incorrect program. This library also has stability issues, from our experience, and it also looks like it is not longer maintained.

* [**FluentIL**](http://fluentil.org) is a cute library which wraps the Reflection.Emit API, and provides a more pleasant fluent one on top of it. It is too a low level for our use cases, though. 