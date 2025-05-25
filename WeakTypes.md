| 类名 | 描述 | 使用场景 |
|------|------|----------|
| `WeakCache<TTargetKey, TCacheKey>` | 弱引用字典式缓存 | 需要为对象关联附加数据但不想阻止GC回收时 |
| `WeakDelegate<TDelegate>` | 弱引用事件处理器集合 | 用于不希望阻止订阅者被GC回收的事件处理器 |
| `WeakQueue<T>` | 弱引用先进先出集合 | 需要弱引用队列语义时 |
| `WeakStack<T>` | 弱引用后进先出集合 | 需要弱引用堆栈语义时 |

## WeakCache<TTargetKey, TCacheKey>

### 基本用法

```csharp
// 创建一个将字符串与其长度信息关联的缓存
var cache = new WeakCache<string, LengthInfo>();

// 添加或更新条目
var myString = "Hello";
cache.AddOrUpdate(myString, new LengthInfo(myString.Length));

// 检索条目
if (cache.TryGetCache(myString, out var lengthInfo))
{
    Console.WriteLine($"长度: {lengthInfo.Value}");
}

// 处理所有存活的条目
cache.ForeachCache((str, info) => 
{
    Console.WriteLine($"{str} 的长度是 {info.Value}");
});
```

### 主要特性
- 操作期间自动清理被回收的引用
- 通过内部锁实现线程安全
- 基于访问模式的定期清理机制

## WeakDelegate<TDelegate>

### 基本用法

```csharp
// 创建弱事件处理器集合
var weakHandlers = new WeakDelegate<EventHandler<EventArgs>>();

// 添加处理器
weakHandlers.AddHandler(MyEventHandler);

// 调用所有存活的处理器
var invocationList = weakHandlers.GetInvocationList();
invocationList?.Invoke(this, EventArgs.Empty);

// 移除处理器
weakHandlers.RemoveHandler(MyEventHandler);
```

### 主要特性
- 防止事件订阅导致的内存泄漏
- 自动清理已被回收的处理器
- 线程安全实现

## WeakQueue<T>

### 基本用法

```csharp
// 创建弱引用队列
var queue = new WeakQueue<MyResource>();

// 添加项目
queue.Enqueue(new MyResource());
queue.EnqueueRange(resourceList);

// 处理项目
while (queue.TryDequeue(out var resource))
{
    resource.DoSomething();
}

// 检查内容
if (queue.TryPeek(out var nextItem))
{
    // 预览下一个项目
}
```

### 主要特性
- 标准的队列操作(带弱引用)
- 自动清理被回收的引用
- 线程安全实现
- 实现 `IEnumerable<T>` 接口

## WeakStack<T>

### 基本用法

```csharp
// 创建弱引用堆栈
var stack = new WeakStack<MyResource>();

// 压入项目
stack.Push(new MyResource());
stack.PushRange(resourceList);

// 处理项目
while (stack.TryPop(out var resource))
{
    resource.DoSomething();
}

// 检查顶部项目
if (stack.TryPeek(out var topItem))
{
    // 查看顶部项目
}
```