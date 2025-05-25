## 简介

基于 State ( 状态 ) 的过渡自动加载框架

- 旨在为WPF动画提供极简的C#实现
- 过渡作用于属性而非依赖属性，更加灵活
- 提供接口以允许任何自定义类参与过渡
- 帧计算模块可拆卸、自定义

## 过渡参数



## 串行动画

> 提供原子过渡，一个元素仅运行一个最新激活的过渡

- 1. 用 Fluent API 构建过渡

```csharp
  var control = new Grid();
  control.Transition()
      .SetProperty(x=>x.Background,Brushes.Red)
      .SetParams((p) =>
      {
          p.Duration = 3;
          p.IsAutoReverse = true;
          p.LoopTime = 2;
      })
      .Start();
```

- 2. 用 TransitionBoard 复用过渡

```csharp
  var control = new Grid();

  var param = new TransitionParams()
  {
      Duration = 3,
      IsAutoReverse = true,
      LoopTime = 2,
  };
  var transition1 = Transition.Create<Grid>()
      .SetProperty(x => x.Background, Brushes.Red)
      .SetParams(param);
  var transition2 = Transition.Create<Grid>()
      .SetProperty(x => x.Width, 100)
      .SetParams(param);

  var transition = Transition.Create([transition1, transition2]);

  control.BeginTransition(transition);

  // Transition.Dispose(control);
```

## 并行动画

> 提供非原子过渡，一个元素可以同时执行多个过渡

```csharp
  var control = new Grid();

  var param1 = new TransitionParams()
  {
      Duration = 3,
      IsAutoReverse = true,
  };
  var param2 = new TransitionParams()
  {
      Duration = 1,
      LoopTime = 15
  };
  var transition1 = Transition.Create<Grid>()
      .SetProperty(x => x.Background, Brushes.Red)
      .SetParams(param1);
  var transition2 = Transition.Create<Grid>()
      .SetProperty(x => x.Width, 100)
      .SetProperty(x => x.Height, 100)
      .SetParams(param2);

  var schedulers = control.BeginTransitions(transition1, transition2);

  // schedulers[0].Dispose();
  // schedulers[1].Dispose();
```

## 自定义插值计算模块

> 构建过渡时，无论使用Fluent API还是TransitionBoard，均可替换指定属性的插值计算逻辑

```csharp
        public void LoadTransition()
        {
            var control = new Grid();
            control.Transition()
                .SetProperty(x => x.Background, Brushes.Red)
                .SetParams(TransitionParams.Hover)
                .SetCalculator(nameof(Grid.Background), Interpolate) // 将 Background 的插值逻辑覆写为自定义的插值逻辑 Interpolate
                .Start();
        }

        public static List<object?> Interpolate(object? current, object? target, double steps)
        {
            List<object?> list = [];

            // 实现自定义的插值逻辑

            return list;
        }
```

## 自定义可过渡类

> 非WPF常见属性也可参与过渡自动生成，且由于依据你自定义插值逻辑执行过渡，效果而言可以很灵活

```csharp
using MinimalisticWPF.StructuralDesign.Animator;

namespace DynamicTest_MinWpf
{
    public class MyClass : IInterpolable
    {
        public List<object?> Interpolate(object? current, object? target, int steps)
        {
            // 要求你提供一个统一方法，计算从 current 到 target 的插值集合 , 总计 steps 个插值

            // 发挥你的想象力，不仅仅是线性插值，一切皆有可能
        }
    }
}
```
