You can easily make user controls have dependency properties with the same name as properties in the ViewModel

## step 1. define viewmodel

```csharp
    public partial class yourcontrol
    {
        [Observable(CanDependency:true)]
        [Dark("#1e1e1e")]
        [Light("White")]
        private Brush background = Brushes.White;
    }
```
## step 2. configure viewmodel

- param1 → DataContext type name
- param2 → The name of the namespace in which the ViewModel is defined. If no class with the same name exists, omit namespace validation

```csharp
  [DataContextConfig("name of viewmodel", "namespace of viewmodel")]
  public partial class yourcontrol
```

💡 Note that the configuration is only used to generate dependent properties; you still need to assign a value to the DataContext of the control

✨ Once configured, the control already contains dependency properties with the same name as properties in the ViewModel.
Here are some options

```csharp
  partial void OnBackgroundChanged(Brush oldValue, Brush newValue)
  {
      
  }
  partial void OnDarkBackgroundChanged(Brush oldValue, Brush newValue)
  {
      
  }
  partial void OnLightBackgroundChanged(Brush oldValue, Brush newValue)
  {
      
  }
```