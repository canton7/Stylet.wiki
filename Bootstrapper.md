The bootstrapper is responsible for bootstrapping your application. It configures the IoC container, creates a new instance of your root ViewModel and displays it using the `WindowManager`. It also provides various other functions, described below.

The bootstrapper comes in two flavoures: `BootstrapperBase<TRootViewModel>`, which requires you to configure the IoC container yourself, and `Bootstrapper<TRootViewModel>`, which uses Stylet's built-in IoC container, StyletIoC.

Example bootstrapper, using StyletIoC:

```csharp
class Bootstrapper : Bootstrapper<MyRootViewModel>
{
   protected override void Configure()
   {
      base.Configure();

      // This is called after Stylet has set up most of its internals, but before it launches your root ViewModel
      // Set up things like logging, services, etc
   }

   protected override void ConfigureIoC(IStyletIoCBuilder builder)
   {
      // Bind your own types. Concrete types are automatically self-bound.
      builder.Bind<IMyInterface>().To<MyType>();
   }

   protected override void OnApplicationStartup(object sender, StartupEventArgs e)
   {
      // Called on Application.Startup. Parse e.Args if you care about those
      // This is called before Stylet configures itself
   }

   protected override void OnApplicationExit(object sender, EventArgs e)
   {
      // Called on Application.Exit
   }

   protected override void OnUnhandledException(object sender, DispatcherUnhandledExceptionEventArgs e)
   {
      // Called on Application.DispatcherUnhandledException
   }
}
```

Using a Custom IoC Container
----------------------------

If you want to use another IoC container with Stylet, derive from `BootstrapperBase<TRootViewModel>`, and override `Configure`, `GetInstance`, `GetAllInstances`, and `BuildUp`.

You'll also want to add the following registrations:

Service               | Implementation       | Scope     | Required
----------------------|----------------------|-----------|---------
IViewManager          | ViewManager          | Singleton | Yes
IWindowManager        | WindowManager        | Singleton | Yes
IMessageBoxViewModel  | MessageBoxViewModel  | Transient | No
IEventAggregator      | EventAggregator      | Singleton | No

For an example, see [NinjectBootstrapper](NinjectBootstrapper).