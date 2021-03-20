## GetManager
```csharp
public static IReadOnlyList<IStaticMonoManager> GetStaticManagers()
```
```csharp
public static IReadOnlyList<IStaticMonoManager> GetInstanceManagers()
```
```csharp
public static IReadOnlyList<IStaticDataManager> GetDataManagers()
```
```csharp
public static T GetManager<T>(SystemFlag flag = SystemFlag.All) where T : class, IStaticManager
```

```csharp
```