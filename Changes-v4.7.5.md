## ✨ Brush transition

solid ←→ solid `Perfectly linear`

linear → solid `Perfectly linear`

radial → solid `Perfectly linear`

solid → linear `Perfectly linear`

solid → radial `Perfectly linear`

linear ←→ linear

|Condition|Effect|
|---------|------|
|With same SpreadMethod|`Perfectly linear`|
||`Transparency mixing`|

radial ←→ radial

|ConditionA|ConditionB|Effect|
|---------|-------|------|
|With same SpreadMethod|With same Center & Origin|`Perfectly linear`|
|||`Transparency mixing`|

brush ←→ brush `Transparency mixing` << This method is used for other unexpected situations

---

## ✨ Arguments for `ThemeAttribute`

### (1) From static field/property

make sure that the field/property is read-write

```csharp
    [Theme(nameof(Background), typeof(Dark), nameof(radial0))]
    [Theme(nameof(Background), typeof(Light), nameof(radial1))]
    public partial class MainWindow : Window
    {
        public static LinearGradientBrush linear0 =
            BrushBuilder.Linear()
            .Start(0,0)
            .Stop(Colors.Violet, 0)
            .Stop(Colors.Yellow, 1)
            .Build();
        public static LinearGradientBrush linear1 =
            BrushBuilder.Linear()
            .Start(0, 0)
            .Stop(Colors.Violet, 0)
            .Stop(Colors.Lime, 0.5)
            .Stop(Colors.Yellow, 1)
            .Build();

        public static RadialGradientBrush radial0 = 
            BrushBuilder.Radial()
            .Center(0.5, 1)
            .Radius(0.5, 1)
            .Reflect()
            .Stop(Colors.Red, 0)
            .Stop(Colors.Blue, 1)
            .Build();
        public static RadialGradientBrush radial1 = 
            BrushBuilder.Radial()
            .Center(0.5, 1)
            .Radius(0.5, 1)
            .Reflect()
            .Stop(Colors.Violet, 0)
            .Stop(Colors.Yellow, 0.5)
            .Stop(Colors.Cyan, 1)
            .Build();
    }
```

###  (2) From Resources

the third argument of ThemeAttribute can be a Key of the Resource

```xml
    <Application.Resources>
        <SolidColorBrush x:Key="WindowBackground1" Color="AliceBlue"/>
        <SolidColorBrush x:Key="WindowBackground2" Color="Red"/>
    </Application.Resources>
```