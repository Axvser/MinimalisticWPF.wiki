为本地/全局快捷方式提供优雅实现，且后期可快速生成支持自动注册/修改全局快捷方式的控件

## Ⅰ 全局快捷方式

### 1. 激活

> 在你的MainWindow中，重写两个函数，或者添加对应的事件以激活全局快捷方式。有一个特殊情况可以省去这一步骤，那就是你的MainWindow使用了本库提供的View功能扩展，这种情况下会在初始化时将对应事件添加进MainWindow。

```csharp
        protected override void OnSourceInitialized(EventArgs e)
        {
            base.OnSourceInitialized(e);

            GlobalHotKey.Awake();
        }

        protected override void OnClosed(EventArgs e)
        {
            GlobalHotKey.Destroy();

            base.OnClosed(e);
        }
```

### 2. 注册

> 即便焦点位于程序外，仍然可以触发
 
```csharp
        [Constructor]
        private void SetHotKey()
        {
            GlobalHotKey.Register(VirtualModifiers.Ctrl | VirtualModifiers.Alt, VirtualKeys.F1, (s, e) =>
            {
                var modifiers = HotKeyHelper.GetModifiers(e.Modifiers); // 修饰符Ctrl+Alt
                var key = e.Keys; // 键F1 ( 全局快捷方式可以有多个修饰符,但具体的Key仅存在一个有效值 )
            });
        }
```

### 3. 注销

```csharp
            GlobalHotKey.Unregister(VirtualModifiers.Ctrl, VirtualKeys.F1);

            GlobalHotKey.Unregister(0x01, 0x7A);
```

## Ⅱ 本地快捷方式

### 1. 注册

> 仅焦点位于元素时能够触发

```csharp
        [Constructor]
        private void SetHotKey()
        {
            LocalHotKey.Register(this, [Key.LeftCtrl, Key.F1], (s, e) =>
            {
                // 本地快捷方式可以有多个修饰符,也可以有多个非修饰符,仅焦点位于控件时可被触发
            });
        }
```

### 2. 注销

```csharp
            LocalHotKey.Unregister(this);

            LocalHotKey.Unregister(this, [Key.LeftCtrl, Key.A]);
```

## Ⅲ 组件生成

### 1. C#部分

> 标注控件为 [HotKeyComponent] ，于是一些属性和方法被自动生成，我们只需要实现两个基本的分部方法，就可以用这个控件来接收用户输入并自动注册快捷方式了

```csharp
    [HotKeyComponent]
    public partial class HotKeyBox : UserControl
    {
        partial void OnHotKeyUpdated() // 热键更新后,文本也更新
        {
            if (CanDefaultHotKeyText)
            {
                Text = key == 0x0000 ?
                    string.Join(" > ", [.. HotKeyHelper.GetNames(modifiers)]) :
                    string.Join(" > ", [.. HotKeyHelper.GetNames(modifiers), key.ToString()]);
            }
        }
        partial void OnHotKeyCovered() // 如果其它Box内出现与此Box相同的热键,此Box注册的热键会被覆盖,此时清空文本
        {
            Text = string.Empty;
        }
    }
```

### 2. XAML部分

> XAML中需要设定KeyDown事件来允许接收键盘事件，需要注意的是，如果元素不可聚焦，需要为元素标注 [Focusable] 或设置 Focusable = true

```xml
 KeyDown="OnHotKeyReceived"
```