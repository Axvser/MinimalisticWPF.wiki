## StringCatcher Class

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

