The EventAggregator is a decentralised, weakly-binding, publish/subscribe-based event manager. Subscribers interesting in a particular event can tell the IEventAggregatorof their interest, and will be notified whenever a publisher publishes that particular event to the IEventAggregator.

Events are classes - do whatever you want with them. For example:

```csharp
class MyEvent { }
```

Subscribers must implement `IHandle<T>`, where `T` is the event type they are interested in receiving (they can of course implement multiple `IHandle<T>`'s for multiple `T`'s. They must then get hold of an instance of the IEventAggregator, and subscribe themselves, for example:

```csharp
class Subscriber : IHandle<MyEvent>, IHandle<MyOtherEvent>
{
   public Subscriber(IEventAggregator eventAggregator)
   {
      eventAggregator.Subscribe(this);
   }

   public void Handle(MyEvent message)
   {
      // ...
   }

   public void Handle(MyOtherEvent message)
   {
      // ...
   }
}
```

Publishers must also get an instance of the IEventAggregator, but they don't need to subscribe themselves - they only need to call IEventAggregator.Publish every time they want to publish an event, for example:

```csharp
class Publisher
{
   private IEventAggregator eventAggregator;
   public Publisher(IEventAggregator eventAggregator)
   {
      this.eventAggregator = eventAggregator;
   }

   public void PublishEvent()
   {
      this.eventAggregator.Publish(new MyEvent());
   }
}
```

Because the IEventAggregator is weakly binding, subscribers don't need to unsubscribe themselves - the IEventAggregator won't retain them. It is however possible for a subscriber to unsubscribe itself if it wants - call `IEventAggregator.Unsubscribe(this)`;

The default `IEventAggregator.Publish` method publishes the event synchronously. You can also call `PublishOnUIThread` to dispatch asynchronously to the UI thread, or `PublishWithDispatcher` and pass any action you want to act as the dispatcher (this can be useful if writing your own methods on IEventAggregator).