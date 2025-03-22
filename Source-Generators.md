## ✨ Field

Automatically generate properties for fields

```csharp
  [Observable]
  private int _id = 0;
  partial void OnIdChanged(int oldValue, int newValue)
  {
      
  }
  partial void OnIdChanging(int oldValue, int newValue)
  {
      
  }
```

## ✨ Constructor

Multiple constructors are generated automatically.Functions with the same parameter list will be called from within the same constructor

```csharp
  [Constructor]
  private void SetDefaultValue()
  {

  }

  [Constructor]
  private void SetDefaultValues(int id, int age)
  {

  }
```