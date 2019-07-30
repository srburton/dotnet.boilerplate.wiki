In software engineering, inversion of control (IoC) is a programming principle. IoC inverts the flow of control as compared to traditional control flow. In IoC, custom-written portions of a computer program receive the flow of control from a generic framework. A software architecture with this design inverts control as compared to traditional procedural programming: in traditional programming, the custom code that expresses the purpose of the program calls into reusable libraries to take care of generic tasks, but with inversion of control, it is the framework that calls into the custom, or task-specific, code. [wikipedia IOC.](https://en.wikipedia.org/wiki/Inversion_of_control)

## Attributes

#### Scoped

```cSharp
[Scoped]
public class Example1
```

#### Singleton

```cSharp
[Singleton]
public class Example2
```

#### Transient

```cSharp
[Transient]
public class Example3
```

## Inheritance

#### IService

```cSharp
public class Example4 : IService<T> {}
```

#### IApplication

```cSharp
public class Example5 : IApplication<T> {}
```

#### IRepository

```cSharp
public class Example6 : IRepository<T> {}
```

#### IScoped

```cSharp
public class Example7 : IScoped<T> {}
```

#### ISingleton

```cSharp
public class Example8 : ISingleton<T> {}
```

#### ITransient

```cSharp
public class Example9 : ITransient<T> {}
```

## Injection

```cSharp

public class Example10
{
    readonly Example1 _example1;
    readonly Example4 _example4;

    public Example10(Example1 example1,
                     IService<Example4> example4)
    {
        _example1 = (Example1)example1;
        _example4 = (Example4)example4;
    }
}

```
