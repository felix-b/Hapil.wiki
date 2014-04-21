Here **Happil** is compared to other similar libraries which I had a chance to use or review.

#### Disclaimer 1

The comparison is based on a future Happil version, which is assumed to include the entire list of tasks currently in the backlog. 

#### Disclaimer 2

I am doing my best to provide as accurate and unbiased comparison as I can. Still, I can make mistakes. If you find an inaccurate conclusion, or a feature in a library which I overlooked, or a flaw in Happil, I would really appreciate you writing me about that in the [Mailing List](https://groups.google.com/forum/?hl=en#!forum/happil-project).

#### List of libraries that participate in the comparison:

* [Castle DynamicProxy](#castle-dynamicproxy)
* [re-motion TypePipe](#re-motion-typepipe)
* re-motion re-mix (TBD)
* LinFu.DynamicProxy (TBD)
* NAspect (TBD)
* impromptu-interface (TBD)
* [Paulo Zemek's DynamicObjects](#paulo-zemeks-dynamicobjects)
* [RunSharp](#runsharp)
* [FluentIL](#fluentil)

### [Castle DynamicProxy](http://www.castleproject.org/projects/dynamicproxy)

An awesome library which provides an elegant, simple, and yet powerful way of decorating objects at runtime. 

#### Advantages over Happil

* Provides built-in integration with Castle Windsor IoC container

#### Disadvantages compared to Happil

* **Interception, Not Implementation**: Castle DynamicProxy was designed for call interception and forwarding. It was not designed for fully-functional implementation of abstractions from scratch. Thus, the whole feature of Convention-over-Implementation does not exist. The library can be stretched to do something close to CoI, but the result is neither elegant nor performance-efficient.
* **Invocation Object**: the way Castle DynamicProxy works is subclassing a proxy, which connects number of statically compiled interceptor classes (which means, regular classes written in C# for example). This approach leaves no choice but to use  the Invocation Object pattern. This pattern introduces performance overhead per each intercepted call, which may become unacceptable in throughput-intensive middleware applications, especially those relying heavily on AOP.
* **Amount of Dynamic Types**: in attempt to reduce performance overhead of Invocation Object, the library generates a new invocation class for each decorated member of each decorated type. In a large application with hundreds or even thousands of decorated types, this approach may end up with tens of thousands of dynamic types being generated.

### [re-motion TypePipe](http://typepipe.codeplex.com/)

A high quality solution, which allows implementation and proxying of CLR types at runtime. The key points of TypePipe are that code generators are participants in a code generation pipeline, and that Reflection.Emit is only a special case of back-end emitter. 

The feature set of TypePipe is similar to that of Happil. The main differences are listed below.

#### Advantages over Happil

* **Abstract Back-End**: should it be necessary to replace Reflection.Emit with a different technology, the code emitting back-end can be replaced with a different implementation.
* **Support of C# dynamic**: TypePipe provides programming constructs for working with dynamic objects.

#### Disadvantages compared to Happil

* **Expression Trees are Not Fun**: the code model of TypePipe is built on top of LINQ expressions, which are extended to support elements of imperative programming. With the exception of constructs like If-Then-Else, Switch-Case, and Try-Catch-Finally, composing method body with TypePipe basically means manually composing expression trees. And manually composing expression trees is no fun.
* **Readability**: code generators look pretty, when all that is needed is a couple of trivial assignments here and there. Coding more complex logic which may take 10 lines of code in C#, results in TypePipe expression trees spanning many more lines. Preparing branches of the tree in advance and combining them under the parent node is possible, but the reader will work hard reconstructing the overall structure of the logic. 
* **Missing Constructs**: TypePipe offers a common Loop expression, while leaving implementation of specialized loops (For, For-Each, While, and Do-While) to the authors of code generators. The Using and the Lock constructs are missing as well. Happil provides all of the mentioned constructs.
* **Strings, Collections, LINQ-to-Objects**: logic that manipulates strings, collections, and uses LINQ, has no privileges in TypePipe. And the thing is, manipulations on strings and collections, with and without LINQ, are the most common tasks performed by majority of algorithms. Happil provides shortcuts for string and collection manipulations, with and without LINQ, which feel more like coding in C#.
* **No Type/Refactor-Safety**: TypePipe API does not enforce type safety of generated code at compile time of the code generator, which Happil does. TypePipe has comprehensive validation of the code tree, but it only works at runtime. TypePipe allows referring to type members by a string name, which is easy broken by rename operations, and is only detected at runtime. Happil enforces using lambda expressions to identify members (except events). Lambda expressions are kept in sync during renames performed in Visual Studio.
* **Convention over Implementation**: convention-based implementation implies templating of member bodies. TypePipe leaves this task to the authors. Happil provides ability to generate multiple members with the same piece of code generator logic, providing also second-level generics in order to keep templates type-safe.
* **Productivity - the Bottom Line**: all the above means less productivity with TypePipe, compared to Happil. Code generators written with Happil are brief, easier to write, easier to read, and easier to maintain. 
* **Runtime Performance**: TypePipe instantiates generated classes with Reflection (Activator.CreateInstance). This can be a performance issue in throughput-intensive applications. In contrast with that, Happil generates a factory method for every constructor of every generated type, and keeps a delegate to that method. Object instantiation in Happil takes only a call to a factory method, which creates a new object using the corresponding constructor.

### [**Paulo Zemek's DynamicObjects**](http://www.codeproject.com/Articles/122827/DynamicObjects-Duck-Typing-in-NET) 

#### Advantages over Happil

TBD

#### Disadvantages compared to Happil

TBD

### [**RunSharp**](https://code.google.com/p/runsharp) 

RuhSharp is another great tool which allows creation of arbitrary dynamic types and code at run-time. It allows too much freedom though, which in the bottom line, makes it harder to implement either of our two use cases. With RunSharp, we feel it is too easy to make a mistake and generate an incorrect program. This library also has stability issues, from our experience, and it also looks like it is not longer maintained.

### [**FluentIL**](http://fluentil.org) 

FluentIL is a cute library which wraps the Reflection.Emit API, and provides a more pleasant fluent one on top of it. It is too a low level for our use cases, though. 