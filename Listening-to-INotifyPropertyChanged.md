It may be easy to implement `INotifyPropertyChanged`, but it's often a bit of a pain to watch such an object for `PropertyChanged` notifications - you need to register an event handler, have it check the property name to see whether it's the one you expect, and unregister the event handler when you're done.

This is such a common problem that Stylet provides a couple of extension methods to make life easier.

`INotifyPropertyChanged.Bind`
-----------------------------


`INotifyPropertyChanged.BindWeak`
---------------------------------

