# StringValidator Function Description and Test Cases

## Method Functionality Comparison Table

| Method Name | Parameters | Purpose | Case Sensitive Affected |
|-------------|------------|---------|-------------------------|
| StartWith | string value, [StringComparison] | Validates the start of a string | Yes |
| EndWith | string value, [StringComparison] | Validates the end of a string | Yes |
| VarLength | int min, int max | Sets a range for the length | No |
| FixLength | int length | Sets a fixed length | No |
| Include | params string[] substrings | Substrings that must be included | Yes |
| Exclude | params string[] substrings | Substrings that must not be included | Yes |
| Slice | int start, string value | Validates substring at a specified position | Yes |
| Regex | string pattern, [RegexOptions] | Regular expression validation | Controlled via RegexOptions |
| OnlyNumbers | - | Allows only numbers | No |
| OnlyLetters | - | Allows only letters | No |
| AllowNull | bool allow | Whether to allow null values | No |
| AllowEmpty | bool allow | Whether to allow empty strings | No |
| AllowWhiteSpace | bool allow | Whether to allow whitespace characters | No |
| AllowedChars | params char[] chars | Set of allowed characters | No |
| DisallowedChars | params char[] chars | Set of disallowed characters | No |
| CaseSensitive | bool caseSensitive | Sets case sensitivity | Affects subsequent rules |

## Test Cases

### Basic Testing

```csharp
// Test basic functionality
var validator1 = new StringValidator()
    .StartWith("Hello")
    .EndWith("World")
    .FixLength(11);

bool result1 = validator1.Validate("Hello World"); // true
bool result2 = validator1.Validate("hello world"); // false (case sensitive)
```

### Case Sensitivity Testing

```csharp
// Test case insensitivity
var validator2 = new StringValidator()
    .CaseSensitive(false)
    .StartWith("Hello")
    .EndWith("World")
    .Include("test");

bool result3 = validator2.Validate("HELLO TEST WORLD"); // true
bool result4 = validator2.Validate("hello test world"); // true
```

### Include/Exclude Testing

```csharp
// Test inclusion and exclusion
var validator3 = new StringValidator()
    .Include("apple", "banana")
    .Exclude("rotten", "bad")
    .VarLength(5, 50);

bool result5 = validator3.Validate("fresh apple and banana"); // true
bool result6 = validator3.Validate("rotten banana"); // false
```

### Character Set Testing

```csharp
// Test allowed/disallowed characters
var validator4 = new StringValidator()
    .AllowedChars('a', 'b', 'c', '1', '2', '3')
    .DisallowedChars('x', 'y', 'z')
    .FixLength(5);

bool result7 = validator4.Validate("a1b2c"); // true
bool result8 = validator4.Validate("abcxy"); // false (contains disallowed characters)
```

### Slice Testing

```csharp
// Test slice validation
var validator5 = new StringValidator()
    .Slice(0, "ID:")
    .Slice(5, "-2023")
    .FixLength(10);

bool result9 = validator5.Validate("ID:123-2023"); // true
bool result10 = validator5.Validate("id:123-2023"); // false (case sensitive)
```

### Regular Expression Testing

```csharp
// Test regular expressions
var validator6 = new StringValidator()
    .Regex(@"^[A-Z]{2}\d{6}$")
    .CaseSensitive(true);

bool result11 = validator6.Validate("AB123456"); // true
bool result12 = validator6.Validate("ab123456"); // false
```

### Boundary Condition Testing

```csharp
// Test boundary conditions
var validator7 = new StringValidator()
    .AllowNull(false)
    .AllowEmpty(false)
    .AllowWhiteSpace(false);

bool result13 = validator7.Validate(null); // false
bool result14 = validator7.Validate(""); // false
bool result15 = validator7.Validate(" "); // false
bool result16 = validator7.Validate("valid"); // true
```

### Comprehensive Testing

```csharp
// Comprehensive testing
var validator8 = new StringValidator()
    .CaseSensitive(false)
    .StartWith("user")
    .EndWith("admin")
    .Include("@", ".")
    .Exclude(" ", "/")
    .VarLength(10, 50)
    .AllowedChars('a'-'z', 'A'-'Z', '0'-'9', '@', '.', '-', '_');

bool result17 = validator8.Validate("USER@domain.com-admin"); // true
bool result18 = validator8.Validate("user@test.org/admin"); // false (contains '/')
```