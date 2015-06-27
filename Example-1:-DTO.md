### Generating data transfer objects with Hapil

Let's say we want to declare our data transfer objects with interfaces, and let Hapil provide the implementations. This makes sense if we want to share DTO interfaces among different tiers of the application, when each tier has different (maybe even contradicting) requirements to DTO implementations.

But let's keep things simple for the purpose of this example. Here are the requirements:
* Implement properties of DTO interface
* Apply **`DataContract`** and **`DataMember`** attributes, including the ability to define custom data contract namespace
* Implement **`INotifyPropertyChanged`** interface, and raise the **`PropertyChanged`** event from property setters, but only if the value has actually changed.

A DTO interface (or _"DTO contract"_) can look like this:
```c#
public interface ICustomer
{
    int Id { get; set; }
    string FullName { get; set; }
    string EmailAddress { get; set; }
}
```
OK, let's start. We need an instance of **`ConventionObjectFactory`**, configured with a pipeline of conventions that would satisfy the requirements. Once we have that, all we need to do is:
```c#
var customer = factory.CreateInstanceOf<ICustomer>().UsingDefaultConstructor();
```
And here is how we instantiate the factory and configure it with conventions:
```c#
1 var factory = new ConventionObjectFactory(
2     new DynamicModule("DynamicTypes.HapilExamples"), // define dynamic assembly
3     new AutomaticPropertiesConvention(), // hereon, define conventions pipeline
4     new DataContractConvention(dataContractNamespace: "urn:hapil.examples"),
5     new NotifyPropertyChangedImplementorConvention(),
6     new NotifyPropertyChangedDecoratorConvention());
```
I numbered the lines because I'm going to explain line by line what's going on there:

1. We instantiate the factory object. Usually, it will be a singleton in your **`AppDomain`**, as it caches generated types (but not their instances!). **`ConventionObjectFactory`** does not provide a static instance property. Instead, you decide how you manage the instancing - for example, with a DI container.
1. The **`DynamicModule`** class encapsulates a dynamic assembly, where generated types belong. Here we create a new dynamic assembly, but usually the same instance of **`DynamicModule`** is shared among all the different object factories in an application.
1. **`AutomaticPropertiesConvention`**, listed below, is responsible for core implementation of the DTO interface. It implements all properties of the interface as automatic - in the same meaning as in C#.
1. **`DataContractConvention`** is responsible for decorating the class with **`DataContractAttribute`**, and decorating the properties with **`DataMemberAttribute`**. As you can see, it receives data contract namespace in constructor parameter, as required.
1. Lines 5 and 6 define two conventions, which are two halves of a whole. The reason is that Hapil defines two different kinds of conventions, _implementation_ and _decoration_. **`NotifyPropertyChangedImplementorConvention`**, as its name implies, is of _implementaion_ kind. It makes the DTO class 'inherit' **`INotifyPropertyChanged`** interface, and implements the **`PropertyChanged`** event member.
1. Decoration conventions are a different beast. They are capable of injecting code into members, and can introduce dependencies into the class being generated. Here **`NotifyPropertyChangedDecoratorConvention`** injects logic into DTO property setters, according to our requirements.

Now that we know what conventions we need for our example, let's implement them.

**AutomaticPropertiesConvention**
```c#
public class AutomaticPropertiesConvention : ImplementationConvention
{
    public AutomaticPropertiesConvention() : 
        base(Will.ImplementPrimaryInterface)
    {
    }
    protected override void OnImplementPrimaryInterface(
        ImplementationClassWriter<TypeTemplate.TInterface> writer)
    {
        writer.DefaultConstructor();
        writer.AllProperties().ImplementAutomatic();
    }
}
```

**DataContractConvention**
```c#
public class DataContractConvention : DecorationConvention
{
    private readonly string m_DataContractNamespace;

    public DataContractConvention(string dataContractNamespace)
        : base(Will.DecorateProperties)
    {
        m_DataContractNamespace = dataContractNamespace;
    }

    protected override void OnClass(
        ClassType classType, DecoratingClassWriter classWriter)
    {
        classWriter.Attribute<DataContractAttribute>(value => value
            .Named(attr => attr.Namespace, m_DataContractNamespace)
            .Named(attr => attr.Name, 
                classType.Key.PrimaryInterface.Name.TrimPrefix("I")));
    }

    protected override void OnProperty(
        PropertyMember member, Func<PropertyDecorationBuilder> decorate)
    {
        decorate().Attribute<DataMemberAttribute>();
    }
}
```

**NotifyPropertyChangedImplementorConvention**
```c#
public class NotifyPropertyChangedImplementorConvention : ImplementationConvention
{
    public NotifyPropertyChangedImplementorConvention()
        : base(Will.ImplementBaseClass)
    {
    }

    protected override void OnImplementBaseClass(
        ImplementationClassWriter<TypeTemplate.TBase> writer)
    {
        writer.ImplementInterface<INotifyPropertyChanged>()
            .AllEvents().ImplementAutomatic();
    }
}
```

**NotifyPropertyChangedDecoratorConvention**
```c#
using TT = Hapil.TypeTemplate;
// . . . 
public class NotifyPropertyChangedDecoratorConvention : DecorationConvention
{
    public NotifyPropertyChangedDecoratorConvention()
        : base(Will.DecorateProperties)
    {
    }

    protected override void OnProperty(
        PropertyMember property, Func<PropertyDecorationBuilder> decorate)
    {
        Local<TT.TProperty> oldValue = null;

        decorate().Setter().OnBefore(w => 
            oldValue = w.Local(
                initialValue: property.BackingField.AsOperand<TT.TProperty>())
        )
        .OnSuccess(w =>
            w.If(w.Arg1<TT.TProperty>() != oldValue).Then(() =>
                w.RaiseEvent(
                    "PropertyChanged", // should use nameof(...) in C# 6.0
                    w.New<PropertyChangedEventArgs>(w.Const(property.Name)))
            )
        );
    }
}
```
Now that we passed through the implementation part, let's see what happened! If we save the dynamic assembly and then decompile it, we can see that the following class was generated:
```c#
[DataContract(Namespace="urn:hapil.examples", Name="Customer")]
public class ConventionObject_Customer : ICustomer, INotifyPropertyChanged
{
    private string m_EmailAddress;
    private string m_FullName;
    private int m_Id;

    public ConventionObject_Customer()
    {
    }
    
    [DataMember]
    public string EmailAddress
    {
        get
        {
            return this.m_EmailAddress;
        }
        set
        {
            string str1 = this.m_EmailAddress;
            this.m_EmailAddress = value;
            if ((value != str1) && (this.PropertyChanged != null))
            {
                this.PropertyChanged(this, new PropertyChangedEventArgs("EmailAddress"));
            }
        }
    }

    [DataMember]
    public string FullName
    {
        get
        {
            return this.m_FullName;
        }
        set
        {
            string str1 = this.m_FullName;
            this.m_FullName = value;
            if ((value != str1) && (this.PropertyChanged != null))
            {
                this.PropertyChanged(this, new PropertyChangedEventArgs("FullName"));
            }
        }
    }

    [DataMember]
    public int Id
    {
        get
        {
            return this.m_Id;
        }
        set
        {
            int num1 = this.m_Id;
            this.m_Id = value;
            if ((value != num1) && (this.PropertyChanged != null))
            {
                this.PropertyChanged(this, new PropertyChangedEventArgs("Id"));
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    public static object <FactoryMethod>1()
    {
        return new ConventionObject_Customer();
    }
}
```
Looks like this class satisfies our requirements. Good job, Hapil.