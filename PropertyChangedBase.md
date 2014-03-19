PropertyChangedBase is base class for types implementing INotifyPropertyChanged, and provides methods for raising PropertyChanged notifications.

Raising Notifications
---------------------

There are a number of ways to raise PropertyChanged notifications, depending on what exactly you want to do.

The most common case is having a property raise a notification each time it's assigned to. PropertyChangedBase provides a nice utility method to help: SetAndNotify. It takes, by reference, a field, and a value to assign to the field. If the field's value != the value, the assignment happens, and a PropertyChanged notification is raised. For example:

```csharp
class MyClass : PropertyChangedBase
{
   private string _name;
   public string Name
   {
      get { return this._name; }
      set { SetAndNotify(ref this._name, value); }
   }
```

If you want to raise a PropertyChanged notification for a property other than the current one, there are a couple of days of achieving that, too. The preferred way is using an expression, as that provides compile-time safety, but you can use a string if you like. See below:

```csharp
class MyClass : PropertyChangedBase
{
   public string Name { get; private set; }

   public void RaiseNameChangedExpression()
   {
      // Preferred, as it provides compile-time safety
      this.NotifyOfPropertyChange(() => this.Name);
   }

   public void RaiseNameChangedString()
   {
      // Not preferred, but is sometimes necessary
      this.NotifyOfPropertyChange("Name");
   }
}
```

Dispatching Events
------------------

By default, PropertyChanged events are raised on the current thread - WPF handles dispatching them to the UI thread itself. If you do want to change this, however, you can! PropertyChangedBase has a property called PropertyChangedDispatcher, which has an `Action<Action>`, and defaults to Execute.DefaultPropertyChangedDispatcher (which you can assign), which has the value `action => action()`, that is, "take the action you were given, and execute it synchronously".

If you want to change this to execute on the UI thread, you can do the following.

To change for all instances of PropertyChangedBase (and BindableCollection\<T\>):

```csharp
class Bootstrapper : Bootstrapper<MyRootViewModel>
{
   public override void Configure()
   {
      base.Configure();
      Execute.DefaultPropertyChangedDispatcher = Execute.OnUIThread;
   }
}
```

To change for just once instance of PropertyChangedBase:

```csharp
class MyClass : PropertyChangedBase
{
   public MyClass()
   {
      this.PropertyChangedDispatcher = Execute.OnUIThread;
   }
}
```