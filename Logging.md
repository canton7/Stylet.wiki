Introduction
------------

Sometimes it's useful to see what Stylet's doing under the hood, particularly if it's not doing something you expect it to, or doing something unexpected.

Thankfully, Stylet can be easily configured to produce logging output, so you can get an insight into what it's doing.

Quick Start
-----------

To quickly enable logging, put the following in your Bootstrapper's OnStart method (or somewhere else called early in the application lifecycle):

```csharp
protected override void OnStart()
{
   Stylet.Logging.LogManager.IsEnabled = true;
}
```