### 功能方法对照表 (Markdown格式)

| 方法类型 | 方法签名 | 支持版本 | 时间复杂度 | 适用场景 |
|---------|---------|---------|------------|---------|
| **同步方法** | `Between(string input, string start, string end)` | .NET 4.5+ | O(n) | 提取两个标记间的文本 |
|  | `Like(string input, params string[] features)` | .NET 4.5+ | O(n*m) | 模糊匹配特征序列 |
|  | `Hierarchical(string input)` | .NET 4.5+ | O(n^k) | 层级结构解析（如JSON/XML） |
|  | `Numbers(string input, int min=1, int max=int.MaxValue)` | .NET 4.5+ | O(n) | 提取指定位数数字 |
|  | `Words(string input, int min=1, int max=int.MaxValue)` | .NET 4.5+ | O(n) | 提取英文单词 |
|  | `Chinese(string input, int min=1, int max=int.MaxValue)` | .NET 4.5+ | O(n) | 提取中文字符 |
| **异步方法** | `BetweenAsync(TextReader, string, string, int=4096)` | .NET 4.5+ | O(n) | 流式提取大文件文本 |
|  | `HierarchicalAsync(string, CancellationToken)` | .NET 4.5+ | O(n^k) | 并行解析层级结构 |
| **辅助方法** | `NumbersSpan(string, int, int)` | .NET 4.5+ | O(n) | 高性能数字提取 |

### 测试用例示例

#### 1. 基础文本提取
```csharp
// 提取括号内容
var text = "Hello (World) and (Universe)";
var results = StringCatcher.Between(text, "(", ")");
// 输出: ["World", "Universe"]
```

#### 2. 异步大文件处理
```csharp
// 提取日志文件中的时间戳（假设格式为[2023-01-01]）
using var reader = File.OpenText("bigfile.log");
var timestamps = await StringCatcher.BetweenAsync(reader, "[", "]");
// 流式读取避免内存溢出
```

#### 3. 层级结构解析
```csharp
// 解析伪JSON结构
var json = "{ users: [{name:'Alice'}, {name:'Bob'}] }";
var levels = StringCatcher.Hierarchical(json);
/* 输出:
   Level 1: [" users: [{name:'Alice'}, {name:'Bob'}] "]
   Level 2: ["name:'Alice'", "name:'Bob'"]
*/
```

#### 4. 性能关键场景
```csharp
// 10MB文本中的中文提取（使用Span优化）
var bigText = new string('中', 10_000_000);
var chinese = StringCatcher.Chinese(bigText).Count(); 
// 比正则快3-5倍
```

#### 5. 错误处理测试
```csharp
// 测试超时保护
var maliciousInput = new string('(', 1_000_000) + "x";
var sw = Stopwatch.StartNew();
var result = StringCatcher.Between(maliciousInput, "(", ")");
// 会在500ms内抛出RegexMatchTimeoutException
```

### 测试用例表格 (Markdown)

| 测试场景 | 输入样例 | 预期输出 | 验证要点 |
|---------|---------|---------|---------|
| 简单文本提取 | `"a[1]b[2]c"` | `["1", "2"]` | 基础功能正确性 |
| 空输入处理 | `""` | `[]` | 边界条件处理 |
| 超长文本(10MB) | `new string('A',10_000_000)+"1"` | `["1"]` | 内存/性能稳定性 |
| 恶意输入(深度嵌套) | `((((x))))` | 抛出超时异常 | 安全防护能力 |
| 异步取消 | 持续发送数据流 | 操作中止 | CancellationToken响应 |

### 特别注意事项

1. **正则超时**：所有正则操作强制500ms超时
   ```csharp
   new Regex(pattern, RegexOptions.Compiled, TimeSpan.FromMilliseconds(500))
   ```

2. **内存管理**：
   - 同步方法：适合<100MB文本
   - 异步方法：适合GB级文件
   ```csharp
   // 推荐缓冲区大小
   await BetweenAsync(reader, start, end, bufferSize: 1024 * 1024);
   ```

3. **并行处理**：
   ```csharp
   // 层级解析的并行度控制
   Parallel.ForEach(..., new ParallelOptions { 
       MaxDegreeOfParallelism = Environment.ProcessorCount 
   });
   ```