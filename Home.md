Happil is a **wrapper library** around .NET **Reflection.Emit**. It fits precisely two use cases of run-time type generation, which we have in mind:

* **Implementation**: Given a compiled interface or an abstract class, generate its fully functional implementation at run-time.
* **Interception**: Decorate objects at run-time for the handling of cross-cutting concerns.

We also have two important qualities in mind:

* Being **easy**: provide happy path for the two use cases; make it hard to create an invalid program.
* Being **lightweight**: generated programs should contain no inherent overhead (CPU/memory), even in large applications, that have thousands of interfaces to implement or intercept.

### Where are we now

The project is in its **very beginning** stage. We crunched some **demos** of how the library will be used, and we are **implementing** a first **few bits** of it.

### Development

The library is developed in **C#**  on **.NET Framework 4.0** and **Visual Studio 2012**. We do it test-driven with **NUnit** and **Moq**. For milestones and branches see [Roadmap](https://github.com/felix-b/Happil/wiki/Roadmap).

### More Information

This **Wiki** is the most **comprehensive** source of internal **design** and user **documentation**. I will be adding more of those soon and I'll try hard to keep everything **up to date** as much as possible. 

### How to Get Involved?

If you like the idea of taking part in this project, please **request membership** in the **mailing list** (listed below), or just send a **pull request**.

### More places to visit

The **Mailing List** is where most of the **communication** takes place: https://groups.google.com/forum/?hl=en#!forum/happil-project

Happil project **website**: http://felix-b.github.io/Happil

