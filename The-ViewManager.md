The ViewManager is one of Stylet's core components, and is responsible for taking a ViewModel, and locating the correct View for it. It then instantiates that View, and binds it to the ViewModel.

This article will teach you how this process works, and how to modify it.

Locating a View
---------------

The default view-location strategy is pretty simple: replace the string "ViewModel" with the string "View" in the type of the ViewModel, then search all configured assemblies for a type with that name.

That's it.

'Configured Assemblies' means all assemblies in the Assemblies property on your bootstrapper. If you want to search more assemblies, add them to this list in your bootstrapper's `Configure` method.

This process is controlled by ViewManager.LocateViewForModel, so if you want to modify it, go ahead and subclass `ViewManager` - see the section at the bottom of this article.


Creating a View
---------------

Once the view type has been identified, it's instantiated using the factory that's passed to its constructor. The bootstrapper sets this up to call into your IoC container by default. `InitializeComponent` is then called, which means you can delete your codebehind if you want.

This is handled by `ViewManager.CreateViewForModel`, if you fancy overriding it.


Binding the View to its ViewModel
---------------------------------

Binding a ViewModel and its corresponding View is pretty straightforward:
 - The View's DataContext is set to the ViewModel.
 - The View's ActionTarget is set to the ViewModel (see [[Actions]]).
 - If the ViewModel implements `IViewAware`, its `AttachView` method is called, and the View passed (see [[Screens and Conductors]]).


Dealing with `View.Model` Changes
---------------------------------

The ViewManager is also responsible for reacting to changes of a `ControlControl`'s `View.Model` attached property - see [[ViewModel First]].

It will grab the new value of the attached property (which should have been bound to a ViewModel instance), and use `CreateViewForModel` and `BindViewToModel` to create a new configured View instance, before setting it as the `ContentControl`'s content.

Creating your own ViewManager
-----------------------------

When Stylet needs the ViewManager, it asks the `IoC.Get` for an instance of `IViewManager`. This means that you can create an implementation of IViewManager you want and register it with the IoC container, and Stylet will pick it up and use it.

A very simplistic example:

```csharp
// MyViewManager.cs

public class MyViewManager : ViewManager
{
   public CustomViewManager(List<Assembly> assemblies, Func<Type, object> viewFactory)
      : base(assemblies, viewFactory)
   { }

   public override UIElement CreateAndSetupViewForModel(object model)
   {
      // This dummy application only has one view, and it's this one :)
      return new SingletonView();
   }
}

// Bootstrapper.cs

public class Bootstrapper : Bootstrapper<MyRootViewModel>
{
   protected override void ConfigureIoC(IStyletIoCBuilder builder)
   {
      builder.Bind<IViewManager>().To(new CustomViewManager(this.Assemblies, type => this.Container.Get(type)));
   }
}
```

And that's it!

A more complete example can be found in the [`Stylet.Samples.OverridingViewManager` sample](https://github.com/canton7/Stylet/tree/master/Samples/Stylet.Samples.OverridingViewManager). 