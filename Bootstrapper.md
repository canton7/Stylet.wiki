The bootstrapper is responsible for bootstrapping your application. It configures the IoC container, creates a new instance of your root ViewModel and displays it using the `WindowManager`. It also provides various other functions, described below.

The bootstrapper comes in two flavoures: `BootstrapperBase<TRootViewModel>`, which requires you to configure the IoC container yourself, and `Bootstrapper<TRootViewModel>`, which uses Stylet's built-in IoC container, StyletIoC.

Example bootstrapper, using StyletIoC:

```csharp
class Bootstrapper : Bootstrapper<MyRootViewModel>
{
   protected override void Configure()
   {
      // This is called after Stylet has set up most of its internals, but before it sets up the IoC container, or launches your root ViewModel
      // Set up things like logging, services, etc
   }

   protected override void ConfigureIoC(IStyletIoCBuilder builder)
   {
      // Bind your own types. Concrete types are automatically self-bound.
      builder.Bind<IMyInterface>().To<MyType>();
   }

   protected override void Launch()
   {
      // This is called after the IoC container has been set up.
      // Calling base.Launch() will launch your root ViewModel.
      // Do anything you need to do after setting up the IoC container here
      base.Launch();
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

Using another IoC container with Stylet is easy. I've included bootstrappers for a number of popular IoC containers in the [Bootstrappers project](https://github.com/canton7/Stylet/tree/master/Bootstrappers). These are all unit-tested but not battle-tested: feel free to customize them.

Note that the Stylet nuget package / dll don't include these, as it would add unnecessary dependencies. Similarly, I don't publish IoC container-specific packages, as that's a waste of effort. Just copy the bootstrapper you want from the above link into your project.

If you want to write your own bootstrapper for another IoC container, that's easy too. Take a look at the bootstrappers above to see what you need to do.