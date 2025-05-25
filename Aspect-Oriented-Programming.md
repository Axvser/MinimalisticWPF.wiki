> 面向切面编程允许你在不修改类型的前提下，动态地扩展/覆写其功能，可以解决在复杂继承树中修改基类可能导致的结构性崩坏后果

## Ⅰ 为属性OR方法启用AOP

> 适用 View OR ViewModel ，若包含携带 [AspectOriented] 的 public 属性/方法 ，则自动产生 Proxy 属性 ，通过 Proxy 代理访问属性OR方法

```csharp
    public partial class Class1
    {
        [AspectOriented]
        public string Property { get; set; } = string.Empty;

        [AspectOriented]
        public void Action()
        {

        }
    }
```

## Ⅱ 动态编辑实例的功能

- 参数解释
  - 参数1. 目标属性OR方法的名字 
  - 参数2. 添加属性OR方法被调用前的逻辑
  - 参数3. 覆盖属性OR方法的逻辑
  - 参数4. 添加属性OR方法被调用后的逻辑

- object? (para, prev) => 委托解释
  - para 属性/方法在被触发时接收到的原始参数
  - prev 上一个环节返回的 object? 值

```csharp
  var c1 = new Class1();

  c1.Proxy.SetMethod(nameof(c1.Action),
      (para, prev) => { MessageBox.Show("Intercept method"); return null; },
      null,
      null);
  c1.Proxy.SetPropertyGetter(nameof(c1.Property),
      (para, prev) => { MessageBox.Show("Intercept getter"); return null; },
      null,
      null);
  c1.Proxy.SetPropertySetter(nameof(c1.Property),
      (para, prev) => { MessageBox.Show("Intercept setter"); return null; },
      null,
      null);
```