### Example1: Data Transfer Objects

Let's say we want to declare our data transfer objects with interfaces, and let Hapil provide the implementations. This makes sense if we want to share DTO interfaces among different tiers of the application, when each tier has different (maybe even contradicting) requirements to DTO implementations.

But let's keep things simple for the purpose of this example. Here are requirements:
* Implement properties of DTO interface
* Apply `DataContract` and `DataMember` attributes, including the ability to define custom data contract namespace
* Implement `INotifyPropertyChanged` interface, and raise the `PropertyChanged` event from property setters, but only if the value has actually changed.

A DTO interface (or "DTO contract") can look like this:
```c#
public interface ICustomer
{
    int Id { get; set; }
    string FullName { get; set; }
    string EmailAddress { get; set; }
}
```
OK, let's start. We need an instance of `ConventionObjectFactory`, configured with a pipeline of conventions that would satisfy the requirements. Once we have that, all we need to do is:
```c#
var customer = factory.CreateInstanceOf<ICustomer>().UsingDefaultConstructor();
```
And here is how we instantiate the factory and configure it with conventions:
```c#
1 var factory = new ConventionObjectFactory(
2     new DynamicModule("DynamicTypes.HapilExamples"), // define dynamic assembly
3     new AutomaticPropertiesConvention(),
4     new DataContractConvention(dataContractNamespace: "urn:hapil.examples"),
5     new NotifyPropertyChangedImplementorConvention(),
6     new NotifyPropertyChangedDecoratorConvention());
```
I numbered the lines because I'm going to explain what's going on there line by line.

