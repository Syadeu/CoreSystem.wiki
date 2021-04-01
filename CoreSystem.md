_Namespace: Syadeu_
```csharp
public sealed class CoreSystem : StaticManager<CoreSystem>
```

[StaticManager](https://github.com/Syadeu/CoreSystem/wiki/StaticManager), 
[StaticDataManager](https://github.com/Syadeu/CoreSystem/wiki/StaticDataManager), 
[MonoManager](https://github.com/Syadeu/CoreSystem/wiki/MonoManager) 를 참조한 모든 객체들의 매니저입니다.

**Inheritance**: [StaticManager\<T>](https://github.com/Syadeu/CoreSystem/wiki/StaticManager) -> [CoreSystem](https://github.com/Syadeu/CoreSystem/blob/main/Runtime/CoreSystem.cs)  

## Overview
* Unity Coroutine 와 흡사한 방법으로 iteration을 백그라운드 스레드에서 실행할 수 있습니다.
* System.ComponentModel 컬렉션을 사용하여 간편하게 워커스레드에 함수를 할당하여 실행 할 수 있습니다.
* 외부 스레드에서 접근하지 못하거나 실행을 허락하지 않는 UnityEngine 네임스페이스 함수 혹은 프로퍼티들을  
메인 스레드에서 가져오거나 실행하도록 넘겨줄 수 있습니다.
* 백그라운드 스레드에서 수행하는 모든 작업들을 Unity Profiler를 통하여 모니터링이 가능합니다.

## Remarks
CoreSystem 개발은 멀티스레드에서 오는 장점을 유니티에서도 사용할 수 있게 초점이 맞춰져 있습니다. UnityEngine 네임스페이스 안의 거의 대부분의 메소드들은 외부 사용자 스레드에서 작동을 허락하지않지만, 이를 살짝 우회하여 유니티 스레드에게 문제되는 해당 메소드만을 넘겨줘 처리하는 방식으로 백그라운드에서 대부분의 연산을 처리하고, 적용 및 표기만 유니티 스레드에서 처리하는 것을 핵심으로 개발 중 입니다.  

이 시스템은 백그라운드 스레드 단 한개와, 복합 병렬 연산을 위한 다수의 워커스레드를 관리하고 있습니다.  

백그라운드 스레드와 유니티 스레드와의 원활한 통신을 위한 ForegroundJob 이 개발되었고, 메인스레드에서 비동기 작업 이후, 결과를 리턴받기 위한 BackgroundJob 도 개발되었습니다.  

유니티 Coroutine 과 마찬가지로, iterator를 CoreSystem에서 동일한 방법으로 백그라운드에서 실행할 수 있습니다. 몇몇 정보를 알 수 없는 유니티 내부 yield 타입을 제외한 나머지는 대부분 지원합니다. 지원되지 않는 yield 타입은 CoreSystemException을 throw 합니다. 

## Description
![1](https://user-images.githubusercontent.com/59386372/111844440-662eef00-8946-11eb-92f1-d43907a11102.PNG)
![2](https://user-images.githubusercontent.com/59386372/111844447-67f8b280-8946-11eb-83a7-da8cdcb7cb3b.PNG)
