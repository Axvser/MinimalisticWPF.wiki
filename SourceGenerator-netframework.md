## 📖 Add `SourceGenerator` To `.NET framework`

#### step 1. edit `.csproj`

```xml
<LangVersion>latest</LangVersion>
```

#### step 2. add generator

solution > references > analyzer > right-click add > find the analyzer .dll

`...\packages\MinimalisticWPF.Generator.2.6.4\analyzers\dotnet\cs\MinimalisticWPF.Generator.dll`

Select and confirm add, and you're ready to start using the source generator !