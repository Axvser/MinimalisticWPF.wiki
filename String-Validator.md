# StringValidator 功能说明与测试用例

## 方法功能对照表

| 方法名 | 参数 | 作用 | 是否受 CaseSensitive 影响 |
|--------|------|------|---------------------------|
| StartWith | string value, [StringComparison] | 验证字符串开头 | 是 |
| EndWith | string value, [StringComparison] | 验证字符串结尾 | 是 |
| VarLength | int min, int max | 设置长度范围 | 否 |
| FixLength | int length | 设置固定长度 | 否 |
| Include | params string[] substrings | 必须包含的子串 | 是 |
| Exclude | params string[] substrings | 不能包含的子串 | 是 |
| Slice | int start, string value | 验证指定位置的子串 | 是 |
| Regex | string pattern, [RegexOptions] | 正则表达式验证 | 通过 RegexOptions 控制 |
| OnlyNumbers | - | 只允许数字 | 否 |
| OnlyLetters | - | 只允许字母 | 否 |
| AllowNull | bool allow | 是否允许null值 | 否 |
| AllowEmpty | bool allow | 是否允许空字符串 | 否 |
| AllowWhiteSpace | bool allow | 是否允许空白字符 | 否 |
| AllowedChars | params char[] chars | 允许的字符集 | 否 |
| DisallowedChars | params char[] chars | 不允许的字符集 | 否 |
| CaseSensitive | bool caseSensitive | 设置大小写敏感 | 影响后续规则 |

## 测试用例

### 基础测试

```csharp
// 测试基本功能
var validator1 = new StringValidator()
    .StartWith("Hello")
    .EndWith("World")
    .FixLength(11);

bool result1 = validator1.Validate("Hello World"); // true
bool result2 = validator1.Validate("hello world"); // false (大小写敏感)
```

### 大小写敏感测试

```csharp
// 测试大小写不敏感
var validator2 = new StringValidator()
    .CaseSensitive(false)
    .StartWith("Hello")
    .EndWith("World")
    .Include("test");

bool result3 = validator2.Validate("HELLO TEST WORLD"); // true
bool result4 = validator2.Validate("hello test world"); // true
```

### 包含/排除测试

```csharp
// 测试包含和排除
var validator3 = new StringValidator()
    .Include("apple", "banana")
    .Exclude("rotten", "bad")
    .VarLength(5, 50);

bool result5 = validator3.Validate("fresh apple and banana"); // true
bool result6 = validator3.Validate("rotten banana"); // false
```

### 字符集测试

```csharp
// 测试允许/禁止字符
var validator4 = new StringValidator()
    .AllowedChars('a', 'b', 'c', '1', '2', '3')
    .DisallowedChars('x', 'y', 'z')
    .FixLength(5);

bool result7 = validator4.Validate("a1b2c"); // true
bool result8 = validator4.Validate("abcxy"); // false (包含禁止字符)
```

### 切片测试

```csharp
// 测试切片验证
var validator5 = new StringValidator()
    .Slice(0, "ID:")
    .Slice(5, "-2023")
    .FixLength(10);

bool result9 = validator5.Validate("ID:123-2023"); // true
bool result10 = validator5.Validate("id:123-2023"); // false (大小写敏感)
```

### 正则测试

```csharp
// 测试正则表达式
var validator6 = new StringValidator()
    .Regex(@"^[A-Z]{2}\d{6}$")
    .CaseSensitive(true);

bool result11 = validator6.Validate("AB123456"); // true
bool result12 = validator6.Validate("ab123456"); // false
```

### 边界条件测试

```csharp
// 测试边界条件
var validator7 = new StringValidator()
    .AllowNull(false)
    .AllowEmpty(false)
    .AllowWhiteSpace(false);

bool result13 = validator7.Validate(null); // false
bool result14 = validator7.Validate(""); // false
bool result15 = validator7.Validate(" "); // false
bool result16 = validator7.Validate("valid"); // true
```

### 综合测试

```csharp
// 综合测试
var validator8 = new StringValidator()
    .CaseSensitive(false)
    .StartWith("user")
    .EndWith("admin")
    .Include("@", ".")
    .Exclude(" ", "/")
    .VarLength(10, 50)
    .AllowedChars('a'-'z', 'A'-'Z', '0'-'9', '@', '.', '-', '_');

bool result17 = validator8.Validate("USER@domain.com-admin"); // true
bool result18 = validator8.Validate("user@test.org/admin"); // false (包含/)
```