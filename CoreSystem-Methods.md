## GetManager
```csharp
public static IReadOnlyList<IStaticMonoManager> GetStaticManagers() { }

public static IReadOnlyList<IStaticMonoManager> GetInstanceManagers() { }

public static IReadOnlyList<IStaticDataManager> GetDataManagers() { }

public static T GetManager<T>(SystemFlag flag = SystemFlag.All) where T : class, IStaticManager { }
```

## Jobs
```csharp
/// 새로운 백그라운드잡 Worker 를 생성하고, 인덱스 번호를 반환합니다.
public static int CreateNewBackgroundJobWorker(bool isStandAlone) { }

public static void ChangeSettingBackgroundWorker(int workerIndex, bool isStandAlone) { }

/// 놀고있는 백그라운드잡 Worker를 반환합니다.
/// 놀고있는 워커가 없을경우, False 를 반환합니다.
public static bool GetBackgroundWorker(out int worker) { }

/// 해당 인덱스의 백그라운드잡 Worker에 job을 할당합니다.
/// 만약 해당 Worker가 리스트에 등록된 Worker가 아니거나 실패하면 False 반환합니다.
public static bool AddBackgroundJob(int workerIndex, BackgroundJob job) { }

/// 해당 인덱스의 백그라운드잡 Worker에 job을 할당합니다.<br/>
/// 만약 해당 Worker가 리스트에 등록된 Worker가 아니거나 실패하면 False 반환합니다.
public static bool AddBackgroundJob(int workerIndex, Action action, out BackgroundJob job) { }

/// 놀고있고 스탠드얼론이 아닌 백그라운드잡 Worker에 해당 잡을 수행시키도록 리스트에 등록합니다.
public static void AddBackgroundJob(BackgroundJob job) { }

/// 놀고있고 스탠드얼론이 아닌 백그라운드잡 Worker에 해당 잡을 수행시키도록 리스트에 등록합니다.
public static BackgroundJob AddBackgroundJob(Action action) { }

/// 유니티 메인 스레드에 해당 잡을 수행하도록 등록합니다.
public static void AddForegroundJob(ForegroundJob job) { }

/// 유니티 메인 스레드에 해당 잡을 수행하도록 등록합니다.
public static ForegroundJob AddForegroundJob(Action action) { }
```