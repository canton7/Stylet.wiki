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