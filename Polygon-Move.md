## ✨ using

```xml
        xmlns:mn="clr-namespace:MinimalisticWPF.MoveBehavior;assembly=MinimalisticWPF"
```

## ✨ draw path

```xml
            <mn:PolygonMove x:Name="move" Height="450" Width="800" 
                            DrawBrush="Cyan" DrawThickness="1" 
                            AnchorSize="30" AnchorBrush="Lime"
                            RenderTime="AnyTime"
                            Duration="7">
                <mn:Anchor Canvas.Left="370" Canvas.Top="314" HorizontalAlignment="Center" VerticalAlignment="Top"/>
                <mn:Anchor Canvas.Left="534" Canvas.Top="94" HorizontalAlignment="Left" VerticalAlignment="Top"/>
                <mn:Anchor Canvas.Left="746" Canvas.Top="263" HorizontalAlignment="Left" VerticalAlignment="Top"/>
            </mn:PolygonMove>
```

## ✨ apply move

The library adjusts the RenderTransform of the control to achieve the movement effect.

```csharp
  control.BeginMove(move);
```