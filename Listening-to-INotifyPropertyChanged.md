It may be easy to implement `INotifyPropertyChanged`, but it's often a bit of a pain to watch such an object for `PropertyChanged` notifications - you need to register an event handler, have it check the property name to see whether it's the one you expect, and unregister the event handler when you're done.

This is such a common problem that Stylet provides a couple of methods to make life easier.

INotifyPropertyChanged.Bind
---------------------------

This is the simplest way of subscribing to PropertyChanged events, and it does so using a strong reference to the subscriber (as normal events do). This means that if you plan on being release while the thing you're subscribing to is still alive, you'll have to remember to unsubscribe.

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

The `x => x.StringProperty` bit is a way of specifying which property you want to observe in a type-safe way. The `x` can be named anything you like, and intellisense will prompt you with a list of properties when you get as far as `x => x.`.

The `newValue => Debug.WriteLine(...)` bit is called every time that property changes.

The `Bind` method actually returns an implementation of `IPropertyChangedBinding`, which has a single `Unbind` method. To remove a binding, call that method. For example:

```csharp
var model = new Model();
// ... 
var binding = model.Bind(x => x.StringProperty, newValue => Debug.WriteLine(String.Format("New value is {0}", newValue)));
// ...
binding.Unbind();
```

WeakEventManager
----------------

Normally, when you subscribe to an event, the thing receiving event notifications will live at least as long as the thing publishing the events, since the thing publishing events ends up with a reference to the thing receiving the event notifications.

This is often undesirable. For example, if you've got a ViewModel that wants to watch for PropertyChanged events on some service that it depends on. There are many ways around this online, but most fall down in edge cases (which result in your event handler mysteriously not being called), while the better ones throw exceptions in those same edge cases. This is discussed in more detail below.

Stylet introduces a pattern which works well, and actually covers the edge cases: the `WeakEventManager`.

Any object which wants to weakly subscribe to PropertyChanged notifications needs to own an instance of an `WeakEventManager`, and this must be retained as long as the object is alive. In practice, this means you'll want to do something like:

```csharp
class MyClass
{
   private readonly IWeakEventManager eventManager = new WeakEventManager();
}
```

To weakly subscribe to a PropertyChanged event, you'll do something like this:

```csharp
var model = new Model();
// ... 
this.eventManager.BindWeak(model, x => x.StringProperty, newValue => Debug.WriteLine(String.Format("New value is {0}", newValue)));
```

The first argument to `BindWeak` is the thing which implements `INotifyPropertyChanged`, and to whose PropertyChanged event you want to subscribe. The second, `x => x.StringProperty`, is a type-safe way of specifying the property name, as before. Finally, the third argument is the handler which is called whenever that property changes.

As before, the `BindWeak` method returns an `IPropertyChangedBinding`, which you can use to unbind the binding.

WeakEventManager with Screen
----------------------------

I agree that the above example is a bit of a mouthful. `Screen` has some sugar baked in to help.

`Screen` owns an `IWeakEventManager` by default, called `weakEventManager` (actually it's a `Lazy<IWeakEventManager>)`. It also defines `BindWeak`, which wraps `IWeakEventManager`'s implementation.

This means that, if you're deriving from `Screen`, you can do something like this:

```csharp
var model = new Model();
// ... 
this.BindWeak(model, x => x.StringProperty, newValue => Debug.WriteLine(String.Format("New value is {0}", newValue)));
```

Technical: Weak Event Subscriptions
-----------------------------------

I'm going to gloss over some of the finer points of delegates, but in basic terms, when you subscribe to an event, you create a new delegate instance, and pass it to the thing owning the event. A delegate consists of (basically) two things: A method to call (the `Method`) property, and an instance to call that method of (the `Target` property).

If you create a delegate which points to an instance method on your class, everything's nice and simple:

```csharp
class MyClass
{
   public MyClass(Model model)
   {
      model.PropertyChanged += new PropertyChangedEventHandler(this.PropertyChangedHandler);
      // or, more concisely
      model.PropertyChanged += this.PropertyChangedHandler;
   {

   public void PropertyChangedHandler(object sender, PropertyChangedEventArgs e)
   {
      // ...
   }
}
```

In that case, a new delegate is creates with its `Target` set to the `MyClass` instance, and its `Method` set to a `MethodInfo` representing your `PropertyChangedHandler` method.

The `model` instance then becomes the owner of that delegate. This means that the `model` instance owns a delegate which owns the `MyClass` instance, meaning that the `MyClass` instance cannot by released until the `model` instance is.

Things start getting a bit more complex when anonymous delegates / lambdas come into play, for example:

```csharp
class MyClass
{
   public MyClass(Model model)
   {
      model.PropertyChanged += delegate { Debug.WriteLine("Hi"); };
      // Or, using lambas (preferred_
      model.PropertyChanged += (o, e) => Debug.WriteLine("Hi");
   }
}
```

Here, the C# compiler has to create a new, special method on your class, which looks something like this:

```csharp
class MyClass
{
   public MyClass(Model model)
   {
      model.PropertyChanged += new PropertyChangedEventHandler(this.<.ctor>b__0);
   }

   [CompilerGenerated]
   private void <.ctor>b__0(object sender, PropertyChangedEventArgs e)
   {
      Debug.WriteLine("Hi");
   }
}
```

(Note the use of an "unspeakable" method name - one containing characters (`<` and `>`) which aren't valid in C#, but are in the CLR).

This start getting event more complex if we have an anonymous delegate/lambda which captures a local variable. Here, the C# compiler needs to generate a whole new embedded class, which keeps a reference to that variable. For example:

```csharp
class MyClass
{
   public MyClass(Model model)
   {
      string test = "test";
      model.PropertyChanged += (o, e) => Debug.WriteLine(test);
   }
}
```

Is compiled into something which looks a bit like:

```csharp
class MyClass
{
   public MyClass(Model model)
   {
      MyClass.<>c__DisplayClass1 cDisplayClass1 = new MyClass.<>c__DisplayClass1();
      c__DisplayClass1.test = "test";
      model.PropertyChanged += new PropertyChangedEventHandler(c__DisplayClass1.<.ctor>b__0);
   }

   [CompilerGenerated]
   private sealed class <>c__DisplayClass1
   {
      public string test;
      public void <.ctor>b__0(object sender, PropertyChangedEventArgs e)
      {
         Debug.WriteLine(this.test);
      }
   }
```

Here, the PropertyChangedEventHandler delegate that's created will have the instance of `<>c__DisplayClass`` as the value of its `Target` property.

This means, that when `MyClass`'s constructor returns, the *only* thing with a reference to that `<>c__DisplayClass1` instance is the delegate. The lifecycle of the `<>c__DisplayClass1` instance is now entirely independent of the `MyClass` instance.

Now, backtracking slightly, the usual way of implementing weak events is to make the delegate's `Target` property a `WeakReference` in some way - usually by having it point to an intermediate class, which in turn has a `WeakReference` to the "real" Target. This means that the Target isn't retained by the delegate.

Of course, this approach doesn't work in the case described above: since the delegate is the only thing with a reference to the `<>c__DisplayClass1` instance, the `<>c__DisplayClass1` instance will be collected immediately if that reference is weak. In this case the event handler will never be called!

Somehow, we need to notice when the `MyClass` instance is released, and also release the `<>c__DisplayClass1` instance at that point. The `WeakEventManager` gives us a way of doing that: since it's owned by the `MyClass` instance, it will be collected when the `MyClass` instance is collected. The `WeakEventManager` can therefore keep a strong reference to the `<>c__DisplayClass1` instance, while the actual delegate used to subscribe to `model.PropertyChanged` can have a `WeakReference` to the `WeakEventManager` instance. Success!