对于WPF开发过程一些细小但常用的功能进行扩展或封装，不属于核心部件

## Ⅰ String Ex

> 验证字符串、捕获字符串，我对这两个很常用的功能做了封装

### 1. Fluent API 字符串验证

```csharp
  var validator = new StringValidator()
      .StartWith("Hello")
      .EndWith("World")
      .VarLength(10,22)
      .Include("beautiful")
      .Exclude("bad")
      .Regex(@"^[A-Za-z\s]+$");

  string testString1 = "Hello beautiful World";
  string testString2 = "Hello bad World";

  MessageBox.Show($"{validator.validate(testString1)} | {validator.validate(testString2)}");
```

### 2. 捕获

#### 2.1 包含

```csharp
```

#### 2.2 相似

```csharp
```

#### 2.3 层级

```csharp
```

## Ⅱ RGB Ex

> 引用类型操作RGBA值，并且A值可以改用Opacity值去操作


## Ⅲ SVG Ex

> 从SVG文件中，自动捕获并拼接所有 d 值，然后自适应到指定的元素内