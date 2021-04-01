_Namespace: Syadeu_
```csharp
public abstract class MonoManager<T> : ManagerEntity, IStaticMonoManager where T : Component, IStaticMonoManager
```

**Inheritance**: [ManagerEntity](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity) -> MonoManager\<T>  
**Implements**: [IStaticMonoManager](https://github.com/Syadeu/CoreSystem/wiki/IStaticMonoManager)

## Overview
* 사용자가 모노스크립트내, 설정값이나 씬마다 유동적으로 배치 할 수 있는 싱글톤 객체를 만들 수 있습니다. 
* StaticManager와 기능과 작동부는 거의 같지만, MonoManager는 초기화 함수가 Awake에서 작동한다는 점이 가장 다릅니다. 

## Remarks
MonoManager는 게임 전역에서 사용되지않거나, 해당 씬에서만 사용되어야되는 싱글톤 객체를 만들기 위한 abstruct class 입니다.  

StaticManager와 동일한 override Property이 존재하고, override ManualInitialize 로 Awake 함수에서 자동으로 초기화 되는 것이 아닌, 사용자가 초기화 타이밍을 결정 할 수 있는 것이 가장 큰 차이점이라고 말할 수 있습니다.  

Override로 StaticManager와 유사하게 만들 수 있지만, Instant 변수에 접근시 싱글톤이 즉시 생성되는 것이 아니기에 이 점을 유의하여야됩니다. 

## Description
