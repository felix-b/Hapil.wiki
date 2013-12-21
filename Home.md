Happil is a **wrapper library** around .NET **Reflection.Emit**. It covers two use cases of run-time type generation:

* **Implementation**: Given a compiled interface or an abstract class, generate its fully functional implementation at run-time.
* **Interception**: Decorate objects at run-time for the handling of cross-cutting concerns.

We also have two **important qualities** in mind:

* Being **easy**: provide easy-to-follow happy path; make it hard to create an invalid program.
* Being **lightweight**: generated programs should contain no inherent overhead (CPU/memory), even in large applications, that have thousands of interfaces to implement or intercept.

### License

The library is available under the [**MIT License**](https://github.com/felix-b/Happil/blob/master/LICENSE).

### Development

The library is developed in **C#**  on **.NET Framework 4.0** and **Visual Studio 2012**. We do it test-driven with [**NUnit**](http://www.nunit.org/) and [**Moq**](https://code.google.com/p/moq/). 

We like to use **ReSharper** for among other useful bits, it automatically applies our [**Coding Conventions**](https://github.com/felix-b/Happil/wiki/Coding-Conventions). 

We also like to use **dotCover** as the test coverage tool.

### Where we are in the process

The project is in its **beginning** stage. We crunched some tests to figure out how the library will be used. We have reached **the first milestone**, which contains end-to-end happy path, and allows implementation of interfaces that consist of void methods with no parameters. 

Towards the second milestone, we are **finalizing** the **API** and the internal **design**, based on what we've learned by now.

Milestones and branches are fully explained in the [**Roadmap**](https://github.com/felix-b/Happil/wiki/Roadmap) page.

### Where to find information

This **Wiki** is the most **comprehensive** source of internal [**Design**](https://github.com/felix-b/Happil/wiki/Design) and user **documentation**. I will be adding more of those soon and I'll try hard to keep everything **up to date** as much as possible. 

### How to Get Involved?

If you like the idea of taking part in this project, please **request membership** in the **mailing list** (listed below), or just send a **pull request**.

### More places to visit

The **Mailing List** is where most of the **communication** takes place: https://groups.google.com/forum/?hl=en#!forum/happil-project

Happil project **website**: http://felix-b.github.io/Happil

