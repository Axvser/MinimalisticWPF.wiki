## StringCatcher Class ⚙️

### Overview
The `StringCatcher` class provides utility methods for extracting substrings from a given input string based on various patterns and conditions.

### Namespace
`MinimalisticWPF`

### Methods
- `Between(string input, string start, string end)`: Extracts substrings that lie between specified start and end strings.
- `Like(string input, params string[] features)`: Extracts substrings that match a pattern formed by the specified features.
- `Hierarchical(string input)`: Extracts hierarchical levels of substrings enclosed in braces.
- `Numbers(string input, int minLength = 1, int maxLength = int.MaxValue)`: Extracts numeric substrings of specified length.
- `Words(string input, int minLength = 1, int maxLength = int.MaxValue)`: Extracts word substrings of specified length.
- `Chinese(string input, int minLength = 1, int maxLength = int.MaxValue)`: Extracts Chinese character substrings of specified length.

### Example
```csharp
string input = "The price is {100} dollars and {200} cents.";
var numbers = StringCatcher.Numbers(input); // Extracts "100" and "200"
var between = StringCatcher.Between(input, "{", "}"); // Extracts "100" and "200"
```

---

## StringValidator Class ⚙️

### Overview
The `StringValidator` class provides a fluent interface for validating strings based on various criteria such as length, content, and patterns.

### Namespace
`MinimalisticWPF`

### Methods
- `StartWith(string value)`: Validates that the string starts with the specified value.
- `EndWith(string value)`: Validates that the string ends with the specified value.
- `VarLength(int min, int max)`: Validates that the string length is within the specified range.
- `FixLength(int length)`: Validates that the string has the exact specified length.
- `Include(params string[] substrings)`: Validates that the string contains all specified substrings.
- `Exclude(params string[] substrings)`: Validates that the string does not contain any of the specified substrings.
- `Slice(int start, string value)`: Validates that the substring at the specified position matches the given value.
- `Regex(string pattern)`: Validates that the string matches the specified regular expression pattern.
- `OnlyNumbers()`: Validates that the string contains only numeric characters.
- `OnlyLetters()`: Validates that the string contains only alphabetic characters.
- `Validate(string input)`: Validates the input string against all specified criteria.

### Example
```csharp
StringValidator validator = new StringValidator()
    .StartWith("Hello")
    .EndWith("World")
    .VarLength(5, 15)
    .Include(" ");

bool isValid = validator.Validate("Hello World"); // Returns true
```