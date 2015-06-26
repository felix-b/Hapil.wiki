### Hello and welcome to Hapil!

Hapil is a .NET library, which generates classes on the fly. No source code involved, the classes are compiled directly into MSIL using Reflection.Emit. 

**The main use case** of Hapil is:

> Given an abstraction, generate its implementation, using certain set of conventions, arranged in a pipeline.

A **Convention** is a class, which contains code generation logic. Instead of writing a monolithic code generator, you can rather decompose it into reusable set of aspects. For example, implementation of **Equals**, **ToString**, or **IComparable** can each be a separate convention, then you can reuse them in multiple object factories. Basically, you can slice it any way you want.

To use Hapil, you do:

1. Author (or reuse) conventions, which are classes deriving from a required base
1. Create a concrete object factory (provided), by configuring it with desired set of conventions
1. Use the above factory to instantiate generated objects 

The special thing about Hapil is its front-end API, which makes conventions short and expressive. In particular, conventions are:
* **Easy to read and maintain**: fluent syntax resembles structure of C# program.
* **Type safe**: generated code is checked for type safety by C# compiler, through the code of convention. If you attempt to generate incorrect code, the convention itself will not compile, in most cases.
* **Refactor safe**: moving/renaming types and members in your application updates code of convention exactly like the rest of your code, either by Visual Studio or add-ons like ReSharper. Or with no tools involved, the convention will not compile until you fix its code. In any way, you will know before you run.
* **Template friendly**: usually, convention logic deals with abstractions, or sets of members, or types of members, which are not known at design time. Hapil's front-end API is built with template-oriented approach in mind, in order to make convention code short and simple in such situations.

### Why use Hapil?

Hapil can help you:

* Improve design of your solution by introducing elements of aspect-oriented programming
* Implement certain architectural decisions, which are not feasible without dynamic type generation
* Simplify and reduce size of your code base
* Make your code more expressive and easy to understand

How this can be achieved? There are several ways.

* **Prefer Convention Over Implementation**. Whenever you identify a recurring implementation pattern for a certain sort of abstractions, you can capture such an implementation as a convention, only once. Then let Hapil create compiled implementations on the fly. This relieves you from implementing every new abstraction and maintaining all of the existing implementations, should a change in the pattern be needed.