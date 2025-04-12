## 1. Click

Quickly add click events to any control

```csharp
    [ClickModule]
    public partial class FloatingOption : UserControl
    {
       // ……
    }
```

## 2. GradientBrush

Parameters can be used to construct Brush in some places, and gradient Brush is also supported, but please note that the current transition algorithm for gradient brush is not perfect, and this issue will be addressed in the next version

(1) RadialGradientBrush

```csharp
    [Theme(nameof(Background), typeof(Dark), 
        ["C", 0, 0,
        "O", 0, 0,
        "X", 3,
        "Y", 1.5,
        "#1e1e1e", 0,
        "#1e1e1e", 0.999,
        "#1e1e1e", 1])]
    [Theme(nameof(Background), typeof(Light), 
        ["C", 0, 0, 
        "O", 0, 0, 
        "X", 3, 
        "Y", 1.5,
        "#1e1e1e", 0,
        "White", 0.001, 
        "White", 1])]
    public partial class MainWindow : Window
    {
       // ……
    }
```

(2) LinearGradientBrush

```csharp
    [Theme(nameof(Foreground), typeof(Light), 
    ["S",0,0,
    "E",1,1,
    "#1e1e1e",0.5,
    "Gray",1])]
    [Theme(nameof(Foreground), typeof(Dark),
    ["S",0,0,
    "E",1,1,
    "White",0.5,
    "Cyan",1])]
    public partial class MainWindow : Window
    {
       // ……
    }
```