Stylet provides several miscellaneous components, which I've found myself needed on every project I write.

`LabelledValue<T>`
-----------------

Sometimes you want to display some object to the user, but you want to associate a custom (string) label with it, which will be displayed by your View. So you create a quick class to wrap up your object and attach this label.

Then you'll want to override ToString so that your View displays just the label, and Equals and GetHashCode so they work properly with things that have a `SelectedItem` of some sort (e.g. `ComboBox`). Finally, you'll want to implement `INotifyPropertyChanged` so that changes to this can be picked up by the View.

This is all that `LabelledValue<T>` is - a class with a string `Label` property and a `T` `Value` property. Plus an overridden `ToString`, `GetHashCode`, `Equals`, and implementing `INotifyPropertyChanged`.


DebugConverter
--------------

On every project ever I've needed to debug a binding. The easiest way of doing this is to put a converter on the binding, which does nothing except log the values it sees. `DebugConverter` is an implementation of such a converter, and will log every call to Visual Studio's Output window, provided you're running a debug build.

Basic usage is very easy:

```xml
<TextBox Text="{Binding MyProperty, Converter={x:Static s:DebugConverter.Instance}}"/>
```

If you want to have several instances active at once, and want to give each one a name (which is includd in its output), you can do this:

```xml
<!-- In any .Resources section - doesn't have to be Window.Resources -->
<Window.Resources>
   <s:DebugConverter x:key="debugConverter" Name="MySpecialName"/>
</Window.Resources>
<!-- Later in code -->
<TextBlock Text="{Binding MyProperty, Converter={StaticResource debugConverter}}"/>
```


BoolToVisibilityConverter
-------------------------

In almost every project I've needed to hide/show an element based on some bool value in the ViewModel. You can do this with DataTriggers, or using a converter.

The converter implementation is very simple: if it reads a true value, it returns one (preconfigured) visibility, if it reads a false value, it returns another.

Basic example usage:

```xml
<!-- In any .Resources section - doesn't have to be Window.Resources -->
<Window.Resources>
   <s:BoolToVisibilityConverter x:key="boolToVisConverter" TrueVisibility="Visible" FalseVisibility="Hidden"/>
<!-- Later in code -->
<TextBlock Visibility="{Binding SomeBoolProperty, Converter={StaticResource boolToVisConverter}}"/>
```

If you want the (usual) case of a converter which uses `Visiblity.Visible` for the true case, and `Visibility.Collapsed` for the false case, there's a shortcut:

```xml
<TextBlock Visibility="{Binding SomeBoolProperty, Converter={x:Static s:BoolToVisibilityConverter.Instance}}"/>
```


`LambdaComparer<T>`
-------------------

Some methods (such as `Enumerable.Distinct`) accept an `IEqualityComparer<T>`, where you want to pass in a lambda (e.g. you want to `type myCollection.Distinct((x, y) => x.SomeProperty == y.SomeProperty)` rather than defining your own `IEqualityComparer<T>` class and passing in a new instance of that).

`LamdaComparer<T>` is a simple implementation of `IEqualityComparer<T>`, which uses the lambda you give it to compare any two `T`'s.

Using the earlier example, `myCollection.Distinct(new LambdaComparer<CollectionElement>((x, y) => x.SomeProperty == y.SomeProperty));`. You could also then write a new extension method on `Enumerable`, which created the new `LambdaComparer<T>`for you.

