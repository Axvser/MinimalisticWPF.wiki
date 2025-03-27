## ✨ System topic following

The dynamic theme system uses dark themes by default, but you can enable other options in App.cs

```csharp
    public partial class App : Application
    {
        public App()
        {
            DynamicTheme.StartWith(typeof(Light)); // Use specified subject [ Light ]

            DynamicTheme.FollowSystem(typeof(Dark)); // Follow the system theme. If the system theme fails to be read, use [ Dark ]
        }
    }
```

---

## ✨ Source generator optimization

- 1. Automatic generation of functions for dynamically obtaining the initial values of fields under different topics is now supported

```csharp
        [Observable]
        [Dark("#1e1e1e")]
        [Light("White")]
        private Brush background = InitializeBackground(Brushes.Transparent);
```

- 2. Strictly limit the scope of CanDependency

Old : In older versions, the CanHover enabled target implicitly set the CanDependency to true, so it could lead to redundancy of the View and even serious errors

```csharp
[Observable(CanHover: true)]
[Dark("#1e1e1e")]
[Light("White")]
private Brush background = DynamicTheme.GetSharedValue(typeof(Class1),typeof(Dark),nameof(Background)) as Brush;
```

New : In the new version, you should strictly use CanDependency and CanHover

```csharp
[Observable(CanHover: true,CanDependency:true)]
[Dark("#1e1e1e")]
[Light("White")]
private Brush background = InitializeBackground(Brushes.Transparent)
```

- 3. The source generator internally uses the fully qualified name of the class whenever possible

Older versions relied entirely on namespaces, which was not rigorous, and the use of fully qualified names could resolve some conflicts

```csharp
  global::System.Windows.Media.Brush
```

