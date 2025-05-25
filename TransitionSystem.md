## 简介

基于 State ( 状态 ) 的过渡自动加载框架

- 旨在为WPF动画提供极简的C#实现
- 过渡作用于属性而非依赖属性，更加灵活
- 提供接口以允许任何自定义类参与过渡
- 帧计算模块可拆卸、自定义

## 过渡参数



## 串行动画



## 并行动画



## 自定义可过渡类

> 框架上限所在之一，非WPF常见属性也可参与过渡自动生成，且由于依据你自定义插值逻辑执行过渡，效果而言可以很灵活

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
