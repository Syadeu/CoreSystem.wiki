_Namespace: Syadeu_
```csharp
public abstract class StaticManager<T> : StaticManagerEntity, IStaticMonoManager where T : Component, IStaticMonoManager>
```

객체 자동 생성 Static 매니저 기본 클래스입니다.

**Inheritance**: [StaticManagerEntity](https://github.com/Syadeu/CoreSystem/wiki/StaticManagerEntity) -> StaticManager  
**Implements**: IStaticMonoManager 

## Overview
* 사용자가 씬에 일일이 오브젝트를 생성하여 컴포넌트를 붙여넣지 않아도 시스템에서 필요에 의해 생성 가능하도록 함
* 백그라운드 스레드에서 접근하여 생성할때도 안전하게 싱글톤을 생성하여 반환하도록 함

## Examples
```csharp
public sealed class ExampleManager : StaticManager<ExampleManager>
{
     // Hierarchy에서 표시될 이름을 설정 할 수 있습니다.
     // 에디터에서만 활용되며, 실제 빌드에는 아무런 기능을 하지 않습니다.
     public override string DisplayName => "Example Manager";
     
     // 이 객체가 씬이 전환될때 파괴될 것인지를 설정 할 수 있습니다.
     // 기본 값은 true입니다.
     public override bool DontDestroy => false;

     // 이 객체가 Hierarchy에서 표시 될 것 인지를 설정 할 수 있습니다.
     // 기본 값은 true입니다.
     public override bool HideInHierarchy => false;

     // 이 객체가 생성될 때, 한번만 호출하는 함수입니다.
     // 백그라운드 스레드에서도 부를 수 있으니 사용에 유의해야 됩니다.
     public override void OnInitialize()
     {
          UnityEngine.Debug.Log("Hello World!");
     }
     // 이 객체가 생성되고 초기화 된 뒤, 맨 마지막에 한번만 호출하는 함수입니다.
     // 백그라운드 스레드에서도 부를 수 있으니 사용에 유의해야 됩니다.
     public override void OnStart()
     {
          UnityEngine.Debug.Log("Hello! I\'m Started!");
     }
}
```