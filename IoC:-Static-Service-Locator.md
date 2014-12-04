Caliburn.Micro came with a static service locator called `IoC`. This let you access the IoC container from anywhere in your code, like this:

```csharp
var vm = IoC.Get<MyDialogViewModel>();
this.windowManager.ShowDialog(vm);
```

Stylet doesn't include an equivalent, and with good reason: I don't want to encourage people to write such horrible code. The Service Locator pattern is frequently termed an anti-pattern. Every class now has a dependency on `IoC` (instead of the *actual* classes it depends on), and you can't tell just by looking at the class's constructor what its dependencies are: you have to scour through the code for calls to `IoC.Get`. 