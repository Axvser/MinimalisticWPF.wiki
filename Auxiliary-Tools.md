对于WPF开发过程一些细小但常用的功能进行扩展或封装，不属于核心部件

## Ⅰ String Ex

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



## Ⅲ SVG Ex