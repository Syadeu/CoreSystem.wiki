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

## Delegates
```csharp
public delegate void Awaiter(int milliseconds);
public delegate void BackgroundWork(Awaiter awaiter);
public delegate void UnityWork();
```

## Events
```csharp
/// <summary>
/// 백그라운드 스레드에서 한번만 실행될 함수를 넣을 수 있습니다.
/// </summary>
public static event BackgroundWork OnBackgroundStart;
/// <summary>
/// 백그라운드 스레드에서 반복적으로 실행될 함수를 넣을 수 있습니다.
/// </summary>
public static event BackgroundWork OnBackgroundUpdate;
/// <summary>
/// 백그라운드 스레드에서 유니티 프레임 동기화하여 반복적으로 실행될 함수를 넣을 수 있습니다.
/// </summary>
public static event BackgroundWork OnBackgroundAsyncUpdate;

/// <summary>
/// 유니티 업데이트 전 한번만 실행될 함수를 넣을 수 있습니다.
/// </summary>
public static event UnityWork OnUnityStart;
/// <summary>
/// 유니티 프레임에 맞춰 반복적으로 실행될 함수를 넣을 수 있습니다.
/// </summary>
public static event UnityWork OnUnityUpdate;
```

```csharp
```