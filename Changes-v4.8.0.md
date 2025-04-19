This example demonstrates how to refresh a frame every 500 milliseconds.

```csharp
    [MonoBehaviour(500)]
    public partial class MainWindow : Window
    {
        partial void Awake()
        {
            // When the constructor is about to finish executing
        }
        partial void Start()
        {
            // Call once before starting the frame update loop
        }
        partial void Update()
        {
            
        }
        partial void LateUpdate()
        {
            // Trigger after the Update() is completed
        }
    }
```