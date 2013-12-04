### Welcome to Happil Wiki

In this project we aim to create a wrapper library around .NET Reflection.Emit API. The library should precisely fit two use cases of run-time type generation, which we have in mind:

* **Implementation**: Given a compiled interface or an abstract class, generate its fully functional implementation at run-time.
* **Interception**: Decorate objects at run-time for the handling of cross-cutting concerns.

We also have two important qualities in mind:

* Being **easy**: provide happy path for the two use cases; make it hard to create an invalid program.
* Being **lightweight**: generated programs should contain no inherent overhead and consume as little CPU cycles and memory as possible, even in large applications having thousands of interfaces to implement or intercept.

### More Information

This Wiki will be the most comprehensive source of internal design and user documentation. I will be adding all of those soon and we will try hard to keep the pages up to date as much as possible. 

### How to Get Involved?

If you like the idea of taking part in this project, please request membership in the mailing list (listed below), or just send a pull request.

### More places to visit

The **Mailing List** (based on **Google Groups**). This is where most of the communication takes place. It can be found here: https://groups.google.com/forum/?hl=en#!forum/happil-project

Happil project **website**: http://felix-b.github.io/Happil

