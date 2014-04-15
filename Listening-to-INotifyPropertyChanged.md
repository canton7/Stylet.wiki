It may be easy to implement `INotifyPropertyChanged`, but it's often a bit of a pain to watch such an object for `PropertyChanged` notifications - you need to register an event handler, have it check the property name to see whether it's the one you expect, and unregister the event handler when you're done.

This is such a common problem that Stylet provides a couple of extension methods to make life easier.

INotifyPropertyChanged.Bind
---------------------------

This is the simplest way of subscribing to PropertyChanged events, and it does so using a strong reference to the subscriber (as normal events do). This means you either have to remember to unsubscribe before being release, or use `BindWeak` below.

Usage is pretty simple. Assuming there's an object of the form:

```csharp
// Can be any implementation of INotifyPropertyChanged - I'm using PropertyChangedBase as it makes the example shorter
class Model : PropertyChangedBase
{
   private string _stringProperty;
   public string StringProperty
   {
      get { return this._stringProperty; }
      set { SetAndNotify(ref this._stringProperty, value); }
   }
}
```

and you want to be notified every time the `StringProperty` property changes. You do so like this:

```csharp
var model = new Model();
// ... 
model.Bind(x => x.StringProperty, newValue => Debug.WriteLine(String.Format("New value is {0}", newValue)));
```

INotifyPropertyChanged.BindWeak
-------------------------------

