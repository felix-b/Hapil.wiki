Happil is a **wrapper library** around .NET **Reflection.Emit** API. 

The goal of the library is to distill the **real use cases** of run-time type generation, and for those, provide **super-duper-happy-path** (I borrow this metaphor from [**NancyFX**](http://nancyfx.org/)).

Two use cases were distilled for the library to focus on:

* **Implementation**: Given a compiled interface or an abstract class, generate its fully functional implementation at run-time. 
* **Interception**: Decorate objects at run-time for the handling of cross-cutting concerns.

There are more **important qualities** the library must provide:

* Being **easy**: provide easy-to-follow happy path; make it hard to create an invalid program. (in other words, **super-duper-happy-path**).
* Being **lightweight**: generated programs should contain no inherent overhead (CPU/memory), even in large applications, that have thousands of interfaces to implement or intercept.

### License

The library is available under the [**MIT License**](https://github.com/felix-b/Happil/blob/master/LICENSE).

### Platform, Methodology, and Tools

The library is developed in **C#**  on **.NET Framework 4.0** and **Visual Studio 2012**. 

The library goes TDD way. TDD is inseparable part of the development, and it is supported by [**NUnit**](http://www.nunit.org/) and [**Moq**](https://code.google.com/p/moq/) unit-testing tools. 

**ReSharper** is helping by automatically applying the [**Coding Conventions**](https://github.com/felix-b/Happil/wiki/Coding-Conventions). **dotCover** is used as the unit test coverage tool.

The development is boxed by incremental milestones. The milestones are named A to Z in alphabetical order, each assigned a name of chemical element. Milestones and branches are fully explained in the [**Roadmap**](https://github.com/felix-b/Happil/wiki/Roadmap) page.

### Where we are in the process

The project has finished its incubation stage, and there is a clear way to go. Some of the fundamental functions are still not implemented, but their design and usage scenarios are well defined by the existing code and tests.

### Where to find information

This **Wiki** is the most **comprehensive** source of internal [**Design**](https://github.com/felix-b/Happil/wiki/Design) and user **documentation**. I will be adding more of those soon and I'll try hard to keep everything **up to date** as much as possible. 

### How to Get Involved?

If you like the idea of taking part in this project, please **request membership** in the **mailing list** (listed below), or just send a **pull request**.

### More places to visit

The **Mailing List** is where most of the **communication** takes place: https://groups.google.com/forum/?hl=en#!forum/happil-project

Happil project **website**: http://felix-b.github.io/Happil

