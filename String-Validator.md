# StringValidator Function description and test case

## Method function comparison table

| Method name | Function | Is | affected by CaseSensitive |
|--------|------|------|---------------------------|
| StartWith | string value, [StringComparison] | verifies that the string starts with | and |
| EndWith | string value, [StringComparison] | verifies that | ends with |
| VarLength | int min, int max | The length range is | no |
| FixLength | int length | Indicates the fixed length. | no |
| Include | params string[] substrings | The mandatory substring | is |
| Exclude | params string[] substrings | excludes |, which is |
| Slice | int start, string value | verifies that the substring | at the specified position is |
| Regex | string pattern, [RegexOptions] | regular expression verification | uses RegexOptions to control |
| OnlyNumbers | - | Only numbers | no |
| OnlyLetters | - | Only the letters | are allowed. No |
| AllowNull | bool allow | whether null values are allowed | no |
| AllowEmpty | bool allow | whether an empty string is allowed | no |
| AllowWhiteSpace | bool allow | Whether whitespace is allowed | no |
| AllowedChars | params char[] chars | The allowed character set | no |
| DisallowedChars | params char[] chars | The disallowed character set | no |
| CaseSensitive | bool caseSensitive | Case-sensitive | affects subsequent rules |

## Test cases

### Basic testing

```csharp
// Test basic functions
var validator1 = new StringValidator()
.StartWith("Hello")
.EndWith("World")
.FixLength(11);

bool result1 = validator1.Validate("Hello World");  // true
bool result2 = validator1.Validate("hello world");  // false (case sensitive)
` ` `

### Case sensitive test

```csharp
// The test is case insensitive
var validator2 = new StringValidator()
.CaseSensitive(false)
.StartWith("Hello")
.EndWith("World")
.Include("test");

bool result3 = validator2.Validate("HELLO TEST WORLD");  // true
bool result4 = validator2.Validate("hello test world");  // true
` ` `

### Include/exclude tests

```csharp
// Test inclusion and exclusion
var validator3 = new StringValidator()
.Include("apple", "banana")
.Exclude("rotten", "bad")
.VarLength(5, 50);

bool result5 = validator3.Validate("fresh apple and banana");  // true
bool result6 = validator3.Validate("rotten banana");  // false
` ` `

### Character set testing

```csharp
// Test allow/deny characters
var validator4 = new StringValidator()
.AllowedChars('a', 'b', 'c', '1', '2', '3')
.DisallowedChars('x', 'y', 'z')
.FixLength(5);

bool result7 = validator4.Validate("a1b2c");  // true
bool result8 = validator4.Validate("abcxy");  // false (contains forbidden characters)
` ` `

### Slice test

```csharp
// Test slice verification
var validator5 = new StringValidator()
.Slice(0, "ID:")
.Slice(5, "-2023")
.FixLength(10);

bool result9 = validator5.Validate("ID:123-2023");  // true
bool result10 = validator5.Validate("id:123-2023");  // false (case sensitive)
` ` `

### Re test

```csharp
// Test regular expressions
var validator6 = new StringValidator()
.Regex(@"^[A-Z]{2}\d{6}$")
.CaseSensitive(true);

bool result11 = validator6.Validate("AB123456");  // true
bool result12 = validator6.Validate("ab123456");  // false
` ` `

### boundary condition test

```csharp
// Test the boundary conditions
var validator7 = new StringValidator()
.AllowNull(false)
.AllowEmpty(false)
.AllowWhiteSpace(false);

bool result13 = validator7.Validate(null);  // false
bool result14 = validator7.Validate("");  // false
bool result15 = validator7.Validate(" ");  // false
bool result16 = validator7.Validate("valid");  // true
` ` `

### Comprehensive test

```csharp
// Comprehensive test
var validator8 = new StringValidator()
.CaseSensitive(false)
.StartWith("user")
.EndWith("admin")
.Include("@", ".")
.Exclude(" ", "/")
.VarLength(10, 50)
.AllowedChars('a'-'z', 'A'-'Z', '0'-'9', '@', '.', '-', '_');

bool result17 = validator8.Validate("USER@domain.com-admin");  // true
bool result18 = validator8.Validate("user@test.org/admin");  // false (contains /)
` ` `