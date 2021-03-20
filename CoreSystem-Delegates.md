## Delegates
```csharp
public delegate void Awaiter(int milliseconds);
public delegate void BackgroundWork(Awaiter awaiter);
public delegate void UnityWork();
```