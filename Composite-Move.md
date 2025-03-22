moves can be concatenated, but note that the transition parameters do not affect the duration of each path

```csharp
control.BeginMove(Move.Create(control, TransitionParams.Move, [move1, move2]));
```