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

A high quality solution which allows implementation and proxying of CLR types at runtime. The key points of TypePipe are that code generators are participants in a pipeline, and that Reflection.Emit is only a special case of back-end emitter. 

The feature set of TypePipe is similar to that of Happil. The main differences are listed below.

##### Advantages over Happil

* **Abstract Back-End**: the back-end emitter can be replaced with a non-Reflection.Emit-based implementation.
* **Closures**: closures for lambda expressions and anonymous delegates are created automatically; though Happil offers author-friendly API for lambda expressions and anonymous delegates, the authors still have to implement closures manually.

##### Disadvantages compared to Happil

* **Codebase is Large**: maybe that's for reason and maybe not - TypePipe's codebase is way larger (=complex) than Happil's one. This is after excluding the code of the dependencies (like re-motion core and re-mix), and after taking into account that Happil still has no Traits and Duck Typing implementations. 
* **Code Model is Not Type-Safe**: the elements of the code model are non-typed, and thus, TypePipe's API does not provide compiler-verifiable type safety of generated code - as opposed to Happil. With Happil, the compiler verifies type safety of the generated code through the generator code.
* **Code Model is Not Refactor-Safe**: with TypePipe, members of inherited types are identified by a string name. Such approach means that the names of types and members referred by generators, are not verifiable by the compiler. In addition, member names are not automatically maintained during refactoring. Also, the IntelliSense assistance to the authors is very limited. With Happil, members are identified through expressions, which allows the compiler to verify code generators, and enables meaningful IntelliSense. This also allows Visual Studio or ReSharper to correctly maintain member names during refactoring.
* **API is Not High Level**: TypePipe's API resembles that of Reflection.Emit and LINQ expressions. Such API is low-level and is hard to use. In contrast, Happil provides a high-level API, which allows structuring code generators in a way similar to a regular C# program. Programming against Happil's API is more fun.
* **Object Instantiation is Reflection-Based**: though generated dynamic types are statically bound, their instantiation is done using Reflection (Activator.CreateInstance). This can become a performance killer in certain circumstances. At the contrary, Happil generates a factory method for every constructor of generated types, and keeps a delegate to that method. Object instantiation in Happil, therefore, is just a call to a delegate.

#### [**RunSharp**](https://code.google.com/p/runsharp) 

##### Overview

RuhSharp is another great tool which allows creation of arbitrary dynamic types and code at run-time. It allows too much freedom though, which in the bottom line, makes it harder to implement either of our two use cases. With RunSharp, we feel it is too easy to make a mistake and generate an incorrect program. This library also has stability issues, from our experience, and it also looks like it is not longer maintained.

#### [**FluentIL**](http://fluentil.org) 

##### Overview

FluentIL is a cute library which wraps the Reflection.Emit API, and provides a more pleasant fluent one on top of it. It is too a low level for our use cases, though. 