## ✨ using

```xml
        xmlns:mn="clr-namespace:MinimalisticWPF.MoveBehavior;assembly=MinimalisticWPF"
```

## ✨ draw path

```xml
            <mn:BezierMove x:Name="move" Height="450" Width="800"
                            DrawBrush="White" DrawThickness="1" 
                            AnchorSize="30" AnchorBrush="White"
                            RenderTime="AnyTime"
                            Duration="2">
                <mn:Anchor Canvas.Left="314" Canvas.Top="115" HorizontalAlignment="Left" VerticalAlignment="Center"/>
                <mn:Anchor Canvas.Left="380" Canvas.Top="29" HorizontalAlignment="Center" VerticalAlignment="Top"/>
                <mn:Anchor Canvas.Left="370" Canvas.Top="314" HorizontalAlignment="Left" VerticalAlignment="Top"/>
            </mn:BezierMove>
```

## ✨ apply move

The library adjusts the RenderTransform of the control to achieve the movement effect.

```csharp
  control.BeginMove(move);
```