### Hello and welcome to Hapil!

Hapil is a .NET library, which generates classes on the fly. No source code involved, the classes are compiled directly into MSIL using Reflection.Emit. 

**The main use case** of Hapil is:

> Given an abstraction, generate its implementation, using certain set of conventions, arranged in a pipeline.

A **Convention** is a class, which contains code generation logic. Instead of writing a monolithic code generator, you can rather decompose it into reusable set of aspects. For example, implementation of **Equals**, **ToString**, or **IComparable** can each be a separate convention, then you can reuse them in multiple object factories. Basically, you can slice it any way you want.

To use Hapil, you do:

1. Author (or reuse) conventions, which are classes deriving from a required base
1. Configure an object factory with desired set of conventions
1. Use above object factory to instantiate generated objects 

The special thing about Hapil is its front-end API, which makes conventions short and expressive. In particular, conventions are:
* **Easy to read and maintain**: fluent syntax resembles structure of C# program.
* **Type safe**: generated code is checked for type safety by C# compiler, through the code of convention. If you attempt to generate incorrect code, the convention itself will not compile, in most cases.
* **Refactor safe**: all types and members (except events) are referenced through Linq expressions. This causes code of conventions to be updated by refactoring tools, exactly like the rest of your code. Or with no refactoring tools involved, the convention will not compile until you fix its code. In any way, you will know you're broken  before you run.
* **Template friendly**: usually, code generation logic in conventions has to deal with abstractions, sets of members, or their types, which are not known at design time. Hapil's front-end API is built with template-oriented approach in mind, in order to make code of conventions as short and simple as possible.

### Example

See [[Hapil In Action]]

