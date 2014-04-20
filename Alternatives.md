Here **Happil** is compared to other similar libraries which I had a chance to use or review:

* [Castle DynamicProxy](#castle-dynamicproxy)
* [re-motion TypePipe](#re-motion-typepipe)
* re-motion re-mix (TBD)
* LinFu.DynamicProxy (TBD)
* NAspect (TBD)
* impromptu-interface (TBD)
* [RunSharp](#runsharp)
* [FluentIL](#fluentil)

#### [Castle DynamicProxy](http://www.castleproject.org/projects/dynamicproxy)

##### Overview

An awesome library which provides an elegant, simple, and yet powerful way of decorating objects at runtime. 

##### Advantages over Happil

* Provides built-in integration with Windsor IoC Container

##### Disadvantages compared to Happil

* **Convention over Implementation**: no such thing in Castle DynamicProxy. The home ground of this library is call interception, not CoI. It can be stretched to something close to CoI, but the result is neither elegant nor performance-efficient.
* **Invocation Object**: the way Castle DynamicProxy works is subclassing a proxy, which connects number of statically compiled interceptor classes (which means, regular classes written in C# for example). This approach leaves no choice but to use  the Invocation Object pattern. This pattern introduces performance overhead, which may become unacceptable in throughput-intensive applications that heavily rely on AOP.
* **Amount of Dynamic Types**: as a mitigation to performance overhead of Invocation Object, the library generates a new invocation class for each decorated member of each decorated component. In a large application with hundreds or even thousands of decorated types, this approach may end up with tens of thousands of dynamic types being generated.

#### [re-motion TypePipe](http://typepipe.codeplex.com/)

##### Overview

##### Advantages over Happil

##### Disadvantages compared to Happil

#### [**RunSharp**](https://code.google.com/p/runsharp) 

##### Overview

RuhSharp is another great tool which allows creation of arbitrary dynamic types and code at run-time. It allows too much freedom though, which in the bottom line, makes it harder to implement either of our two use cases. With RunSharp, we feel it is too easy to make a mistake and generate an incorrect program. This library also has stability issues, from our experience, and it also looks like it is not longer maintained.

#### [**FluentIL**](http://fluentil.org) 

##### Overview

FluentIL is a cute library which wraps the Reflection.Emit API, and provides a more pleasant fluent one on top of it. It is too a low level for our use cases, though. 