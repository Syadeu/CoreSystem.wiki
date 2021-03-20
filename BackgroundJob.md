_Namespace: Syadeu_
```csharp
public class BackgroundJob : IJob
```

백그라운드 스레드에서 단일 [Action](https://docs.microsoft.com/ko-kr/dotnet/api/system.action?view=net-5.0)을 실행할 수 있는 잡 클래스입니다.

**Inheritance**: [Object](https://docs.microsoft.com/ko-kr/dotnet/api/system.object?view=net-5.0) -> BackgroundJob  
**Implements**: [IJob](https://github.com/Syadeu/CoreSystem/wiki/IJob)

## Overview
* 간편하게 람다로 메소드를 워커스레드에게 수행시키도록 할 수 있습니다.
* 여러 잡들을 묶어 병렬 수행을 시킬 수 있습니다.

## Remarks
BackgroundJob은 [IJob](https://github.com/Syadeu/CoreSystem/wiki/IJob)을 상속받아, 전혀 다른 스레드에서 수행되는 [ForegroundJob](https://github.com/Syadeu/CoreSystem/wiki/ForegroundJob)과도 연결되어 사용할 수 있습니다.
BackgroundJob은 delegate를 저장해야됨으로 객체로 구현이 되어있는데, 이로인한 상대적으로 느린 메모리 접근 속도를 항상 염두하며 사용하여야 됩니다.
반복적으로 호출되는 함수는 생성후 재사용(BackgroundJob.Start()는 할당한 메소드가 실패하지않았다면 자동으로 초기화하여 할당한 메소드를 다시 수행하도록 등록합니다)을 하여 최대한 Managed-Memory 영역에 할당비율을 줄이도록 해야할 것 입니다.

## Description
일반적인 방법으로, 손쉽게 워커 스레드에게 잡을 할당하는 방법인
[CoreSystem](https://github.com/Syadeu/CoreSystem/wiki/CoreSystem).
[AddBackgroundJob](https://github.com/Syadeu/CoreSystem/wiki/CoreSystem-AddBackgroundJob)
(System.[Action](https://docs.microsoft.com/ko-kr/dotnet/api/system.action?view=net-5.0) action) 
을 통해 이 객체를 반환받을 수 있지만, 생성자를 통한 백그라운드잡 생성은 보다 복잡한 작업을 가능하게 해줍니다.