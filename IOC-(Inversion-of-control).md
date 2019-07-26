## IOC (Inversion of control)

In software engineering, inversion of control (IoC) is a programming principle. IoC inverts the flow of control as compared to traditional control flow. In IoC, custom-written portions of a computer program receive the flow of control from a generic framework. A software architecture with this design inverts control as compared to traditional procedural programming: in traditional programming, the custom code that expresses the purpose of the program calls into reusable libraries to take care of generic tasks, but with inversion of control, it is the framework that calls into the custom, or task-specific, code. [wikipedia IOC.](https://en.wikipedia.org/wiki/Inversion_of_control)


## Attributes

```cSharp

[Scoped]
[Singleton]
[Transient]

```

## Inheritance

```cSharp
IService<T>
IApplication<T>
IRepository<T>
IScoped<T>
ISingleton<T>
ITransient<T>
```

## Examples

###### Container register 

```cSharp

//IService alias (trasient)
public class Example1 : IService<Example1> { }

//IApplication alias (trasient)
public class Example2 : IApplication<Example2> { }

//IRepository alias (trasient)
public class Example3 : IRepository<Example3> { }

public class Example4 : IScoped<Example4> { }

public class Example5 : ISingleton<Example5> { }

public class Example6 : ITransient<Example6> { }

[Scoped]
public class Example7 { }

[Singleton]
public class Example8 { }

[Transient]
public class Example9 { }

```

###### Injection 

```cSharp

public class Example10
{
    readonly Example1 _example1;

    public Example10(IService<Example1> example1)
    {
        _example1 = (Example1)example1;
    }
}

```
