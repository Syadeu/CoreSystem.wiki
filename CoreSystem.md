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

## Description
![1](https://user-images.githubusercontent.com/59386372/111844440-662eef00-8946-11eb-92f1-d43907a11102.PNG)
![2](https://user-images.githubusercontent.com/59386372/111844447-67f8b280-8946-11eb-83a7-da8cdcb7cb3b.PNG)
