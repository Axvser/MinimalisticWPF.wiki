Allows you to dynamically override, extend, and intercept methods without modifying the source code of a class

## ✨ Mark targets

```csharp
    internal partial class Class1
    {
        [AspectOriented]
        public string Property { get; set; } = string.Empty;

        [AspectOriented]
        public void Action()
        {

        }
    }
```

## ✨ Set up custom logic

- Method parameters
  - first → Before the method is called
  - second → Original logic, passing null means no coverage
  - third → After the method is called
- Delegate parameters
  - para → The arguments received when the method is called
  - last → The return value of the previous step

```csharp
  var c1 = new Class1();

  c1.Proxy.SetMethod(nameof(c1.Action),
      (para, last) => { MessageBox.Show("Intercept method"); return null; },
      null,
      null);
  c1.Proxy.SetPropertyGetter(nameof(c1.Property),
      (para, last) => { MessageBox.Show("Intercept getter"); return null; },
      null,
      null);
  c1.Proxy.SetPropertySetter(nameof(c1.Property),
      (para, last) => { MessageBox.Show("Intercept setter"); return null; },
      null,
      null);

  c1.Proxy.Action();
  var a = c1.Proxy.Property;
  // Members are accessed through Proxy
```