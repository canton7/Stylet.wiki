It's hard to compare the performance of different IoC containers. Added complexity usually comes at a performance cost, so the more featureful contains are almost always going to be slower.

However, the numbers are quite interesting to look at, so here's Munq's benchmark, modified to add StyletIoC.

```
Running 500000 iterations for each use case.
                          Test:        Ticks -         mSec -   Normalized
              No IOC Container:      160,838 -        97.10 -         1.00
                     StyletIoC:      433,498 -       261.71 -         2.70
                          Munq:    3,016,180 -     1,820.91 -        18.75
                         Unity:   52,369,802 -    31,616.33 -       325.61
                       Autofac:   72,553,587 -    43,801.55 -       451.10
                  StructureMap:   15,168,487 -     9,157.41 -        94.31
                      Ninject2:  266,995,618 -   161,188.75 -     1,660.03
                       Windsor:  171,324,656 -   103,430.94 -     1,065.20
              StyletIoCFactory:    4,177,596 -     2,522.07 -        25.97
                   MunqFactory:    3,584,182 -     2,163.82 -        22.28
                AutofacFactory:   27,549,018 -    16,631.70 -       171.28
           StructureMapFactory:   20,730,600 -    12,515.33 -       128.89
               Ninject2Factory:  214,958,708 -   129,773.38 -     1,336.49
    No IOC Container Singleton:       26,255 -        15.85 -         0.16
            StyletIoCSingleton:      186,385 -       112.52 -         1.16
                 MunqSingleton:      405,912 -       245.05 -         2.52
                UnitySingleton:    8,289,601 -     5,004.54 -        51.54
              AutofacSingleton:    3,613,793 -     2,181.69 -        22.47
         StructureMapSingleton:    5,159,109 -     3,114.62 -        32.08
             Ninject2Singleton:   31,179,807 -    18,823.66 -       193.86
              WindsorSingleton:    2,353,296 -     1,420.72 -        14.63
                          Hiro:      258,820 -       156.25 -         1.61
```

The entries at the top, with no suffix, are there the container's responsible for figuring out how to instantiate the type - e.g. `builder.Bind<ISomeType>().To<SomeType>()`. The entries ending with 'Factory' are where the bindings were created using e.g. `builder.Bind<ISomeType>().To(container => new SomeType(container.Get<ISomeDependency>()))`, while those ending with 'Singleton' are where the container was configured to always return the same instance for each type.

An interesting observation is that StyletIoC isn't *much* slower than simply instantiating the type - in fact, StyletIoC actually instantiates the type as quickly as native code, it's figuring out which type to instantiate which adds the extra.

Another is that, in the Factory and Singleton cases, StyletIoC is pretty much the same speed as Munq. When it comes to the container being responsible for figuring out how to instantiate an instance of the type itself, however, StyletIoC is quicker by more than an order of magnitude. This is thanks for some clever use of C#'s expressions, covered in [[StyletIoC Technical]].

