### Overview
The `RGB` class represents a color in the RGB color model, with optional alpha (transparency) component. It provides methods for color manipulation, interpolation, and conversion to other color formats.

### Namespace
`MinimalisticWPF`

### Constructors
- `RGB()`: Initializes a new instance of the `RGB` class with default values (R=0, G=0, B=0, A=255).
- `RGB(int r, int g, int b)`: Initializes a new instance of the `RGB` class with specified red, green, and blue values, and default alpha (255).
- `RGB(int r, int g, int b, int a)`: Initializes a new instance of the `RGB` class with specified red, green, blue, and alpha values.

### Properties
- `R`: Gets or sets the red component (0-255).
- `G`: Gets or sets the green component (0-255).
- `B`: Gets or sets the blue component (0-255).
- `A`: Gets or sets the alpha component (0-255).
- `Opacity`: Gets or sets the opacity as a double value (0.0-1.0).
- `Color`: Gets the color as a `System.Windows.Media.Color` object.
- `SolidColorBrush`: Gets the color as a `SolidColorBrush`.
- `Brush`: Gets the color as a `Brush`.

### Methods
- `FromString(string color)`: Creates an `RGB` object from a color string.
- `FromColor(Color color)`: Creates an `RGB` object from a `Color` object.
- `FromBrush(Brush brush)`: Creates an `RGB` object from a `Brush`.
- `ToString()`: Returns the string representation of the color.
- `Equals(object obj)`: Determines if the current `RGB` object is equal to another object.
- `Interpolate(object current, object target, int steps)`: Interpolates between two `RGB` objects.
- `Clone()`: Creates a copy of the current `RGB` object.

### Example
```csharp
RGB color1 = new RGB(255, 0, 0); // Red
RGB color2 = new RGB(0, 0, 255, 128); // Blue with 50% opacity
Color color = color1.Color;
SolidColorBrush brush = color2.SolidColorBrush;
