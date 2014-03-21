Here you'll learn how to create a new StyletIoC container, and register your services on it.

Getting Started - The Builder
-----------------------------

Creating a new container is a two-step process. First you must create a new `StyletIoCBuilder`, and register all of your services on it. When you're done, you call `StyletIoCBuilder.BuildContainer()`, which will create a new `IContainer`. This ensures that a container is completely immutable, which simplifies quite a few things.

For example:

```csharp
// First, create the builder
var builder = new StyletIoCBuilder();

// Configure the builder
builder.Bind<IVehicle>().To<HotHatchback>();

// When you're done, create a new `IContainer` from the builder
IContainer ioc = builder.BuildContainer();

// Now you can use this to resolve instances of services
var vehicle = ioc.Get<IVehicle>();
```

Different Ways Of Creating Types
--------------------------------

As discussed previously, the purpose of StyletIoC is to take a request for a service type, and return an instance of something implementing that service, using the rules you configured using the `StyletIoCBuilder`. It can use a couple of different techniques to create that instance, though.

### Type Bindings

The simplest is called a "type binding". You tell it the service type, and the type which implements that service, and it will figure out how to construct that type itself. For example:

```csharp
builder.Bind<IVehicle>().To<HotHatchback>();
```

This tells StyletIoC "whenever I ask you for an `IVehicle`, create a new `HotHatchback` using an appropriate constructor.

You can of course bind a service to itself, so long as that service is a concrete type. This is called a "self binding". For example:

```csharp
builder.Bind<HotHatchback>().To<HotHatchback>();
// Or, more clearly:
builder.Bind<HotHatchback>().ToSelf();
```

This tells StyletIoC "whenever I ask you for a `HotHatchback`, give me a `HotHatchback` with all of its dependencies already populated".

You can also use the non-generic overloads if you wish:

```csharp
builder.Bind(typeof(IVehicle)).To(typeof(HotHatchback));
```

### Factory Bindings

If, for some reason, you want to tell StyletIoC *exactly* how to construct your type, you can pass it a delegate to call. This is called a "factory binding". For example:

```csharp
builder.Bind<IVehicle>().To(container => new HotHatchback());
```

The `container` parameter there is an `IContainer`, and you can use it if your constructor needs dependencies injecting into it, for example:

```csharp
builder.Bind<IVehicle>().To(container => new HotHatchback(container.Get<Engine>()));
```

Of course, self-bindings work here too:

```csharp
builder.Bind<HotHatchback>().To(container => new HotHatchback());
```

Different Scopes
----------------

### Transient Scope

By default, StyletIoC will create a new instance of a given type every time you ask it - this is called "transient scope". See:

```csharp
var car1 = ioc.Get<IVehicle>();
var car2 = ioc.Get<IVehicle>();
Assert.AreNotEqual(car1, car2);
```

### Singleton Scope

However, you can also tell it to only create one instance of a service, ever, and return that one instance every time you ask it. This is called "singleton scope", and is very useful if your application does have singletons (most do), as it saves you from having a traditional Singleton object, which are notoriously hard to mock for unit tests.

```csharp
builder.Bind<IConfigurationManager>().To<ConfigurationManager>().InSingletonScope();
var ioc = builder.BuildContainer();

var configManager1 = ioc.Get<IConfigurationManager>();
var configManager2 = ioc.Get<IConfigurationManager();

Assert.AreEqual(configManager1, configManager2);
```

Of course, this also works with factory bindings (where the factory will only be called once, ever):

```csharp
builder.Bind<IConfigurationManager>().ToFactory(container => new ConfigurationManager());
```

Note that singletons are scoped to the binding in which they're defined, see:

```csharp
builder.Bind<IConfigurationManager>().To<ConfigurationManager>().InSingletonScope();
builder.Bind<ConfigurationManager>().ToSelf();

var ioc = builder.BuildContainer();

var configManager1 = ioc.Get<IConfigurationManager>();
var configManager2 = ioc.Get<ConfigurationManager>();

Assert.AreNotEqual(configManager1, configManager2);
```

If you *really* want these both to return the same instance, take advantage of factory bindings:

```csharp
builder.Bind<ConfigurationManager>().ToSelf().InSingletonScope();
builder.Bind<IConfigurationManager>().ToFactor(container => container.Get<ConfigurationManager>());
```

Binding Multiple Types To A Single Service
------------------------------------------

TODO

Binding Generic Types
---------------------

TODO

Autobinding
-----------

StyletIoC is capable of creating bindings automatically for you.

### Autobinding All Concrete Types

To search the current assembly for all concrete types, and self-bind all of them, simple call

```csharp
builder.AutoBind();
```

There are overloads for passing in other assemblies to search, as well.

This is useful in an MVVM application, as it allows StyletIoC to resolve any of your ViewModels.

### Binding a service to all implementations

You can also bind a service to all types which implement it, for example:

```csharp
interface IVehicle { ... }
class HotHatchback : IVehicle { ... }
class OldBanger : IVehicle { ... }

builder.Bind<IVehicle>().ToAllImplementations();

var ioc = builder.BuildContainer();

IEnumerable<IVehicle> vehicles = IoC.GetAll<IVehicle>(); // Returns { new HotHatchback(), new OldBanger() }
```

Again, there are also overloads allowing you to specify which assemblies to search.

This can be useful on its own (think finding all plugins), but is particularly useful when combined with unbound generics. For example:

```csharp
interface IValidator<T> { ... }
class IntValidator : IValidator<int> { ... }
class StringValidator : IValidator<string> { ... }

builder.Bind(typeof(IValidator<>)).ToAllImplementations();

var ioc = builder.BuildContainer();

var intValidator = ioc.Get<IValidator<int>>(); // Returns an IntValidator
var stringValidator = ioc.Get<IValidator<string>>(); // Returns a StringValidator
```
