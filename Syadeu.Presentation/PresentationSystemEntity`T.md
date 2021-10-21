_Namespace: Syadeu.Presentation_  
_File: [PresentationSystemEntity.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/PresentationSystemEntity.cs)_

```csharp
public abstract class PresentationSystemEntity<T> : PresentationSystemEntity where T : PresentationSystemEntity
```

[PresentationManager](https://github.com/Syadeu/CoreSystem/wiki/PresentationManager) 에서 수행할 시스템의 Entity 클래스입니다.

인스턴스를 생성하여 인스턴스 값으로만 작동하도록 개발되었습니다.

`static` 값이 있으면 Dispose를 `override` 하여 해당 값을 초기화하세요.
C#에서는 클래스가 소멸해도 해당 인스턴스의 `static` 필드, `Property` 값은 메모리에서 해제되지 않습니다.

**Inheritance**: [PresentationSystemEntity](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity) -> PresentationSystemEntity\<T>  
**Derived**: [EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem), [EntityBoundSystem](https://github.com/Syadeu/CoreSystem/wiki/EntityBoundSystem), [EntityRaycastSystem](https://github.com/Syadeu/CoreSystem/wiki/EntityRaycastSystem), EventSystem,  [GameObjectProxySystem](https://github.com/Syadeu/CoreSystem/wiki/GameObjectProxySystem), DataContainerSystem, MapSystem, GridSystem, RenderSystem, SceneSystem

## Overview

* [PresentationGroupEntity](https://github.com/Syadeu/CoreSystem/wiki/PresentationGroupEntity) 에 등록할 시스템을 정의할 수 있습니다

## Remarks

## Description

아래는 시스템의 워크 플로우에 대해 다이어그램으로 설명합니다.

[[/Syadeu.Presentation/resources/presentationsystementity-flow_2.png]]

## Examples

```csharp
public sealed class TestSystem : PresentationSystemEntity<TestSystem>
{
    // PresentationSystem 은 그룹 내 각각의 위치에서 실행될 메소드를
    // 정확하게 정의할 수 있도록 설계되었습니다.
    // 또한, 불필요한 메소드 호출을 피하기위해 그룹내 해당 위치에
    // 매 프레임마다 호출할 여부를 결정하여야 합니다.
    public override bool EnableBeforePresentation => true;
    public override bool EnableOnPresentation => false;
    public override bool EnableAfterPresentation => true;
    
    // OnInitialize 메소드는 이 시스템이 속한 그룹에서
    // 시작 명령이 내려졌을때 가장 먼저 호출되는 초기화 메소드입니다.
    // 여기서 초기화에 필요한 모든 메소드들을 실행할 수 있으며, 비용별로 분산하여
    // 비용이 큰 메소드는 OnInitializeAsync() 에 할당할 수 있습니다.
    protected override PresentationResult OnInitialize()
    {
        // 이 시스템이 필요한 다른 시스템을 등록합니다.
        // 요청한 시스템은 OnStartPresentation() 메소드부터 반환되어
        // 사용될 수 있습니다.
        RequestSystem<EntitySystem>(Bind);
        
        // 여기서 아래 메소드는 NullReferenceException 을 throw 합니다.
        // m_EntitySystem.CreateEntity(~~)
        
        return base.OnInitialize();
    }
    protected override PresentationResult OnInitializeAsync()
    {
        RequestSystem<RenderSystem>(Bind);
        
        return base.OnInitializeAsync();
    }
    
    protected override PresentationResult OnStartPresentation()
    {
        // 이 메소드 부터 요청한 시스템을 사용할 수 있습니다.
        m_EntitySystem.CreateEntity(~);
        m_RenderSystem.Frustrum;
    }
    
    private EntitySystem m_EntitySystem;
    private void Bind(EntitySystem other)
    {
        m_EntitySystem = other;
    }
    
    private RenderSystem m_RenderSystem;
    private void Bind(RenderSystem other)
    {
        m_RenderSystem = other;
    }
    
    protected override PresentationResult BeforePresentation()
    {
        // 시스템은 EnableBeforePresentation 가 true 이므로,
        // 이 단계를 사용합니다.
    }
    protected override PresentationResult OnPresentation()
    {
        // 시스템은 EnableOnPresentation 가 false 이므로,
        // 이 단계를 사용하지않습니다.
        UnityEngine.Debug.Log("This will never run");
    }
}
```



아래는 시스템 내에서 Unity.Jobs 를 할당하는 방법에 대해 설명합니다.

```csharp
// 아래는 GameObjectProxySystem 의 AfterPresentation() 중 일부입니다.

protected override PresentationResult AfterPresentation()
{
    /*
    	Some data works..
    */
    if (m_ClusterUpdates.Count > 0)
    {
        NativeArray<ClusterUpdateRequest> requests = m_ClusterUpdates.ToArray(Allocator.TempJob);
        ClusterUpdateJob clusterUpdateJob = new ClusterUpdateJob
        {
            m_ClusterData = m_ClusterData.AsParallelWriter(),
            m_Requests = requests
        };
        // 생성한 Unity.Jobs 를 OnPresentation() 단계에 오기전
        // 무조건 완료하도록 등록합니다.
        // 이 잡은 이후 아래와 같은 순서를 따릅니다.
        // AfterPresentation -> BeforePresentation 
        // -> (Complete clusterUpdateJob)
        // -> OnPresentation -> AfterPresentation -> ...
        ScheduleAt(JobPosition.On, clusterUpdateJob, requests.Length);
    }
	/*
    	Some data works..
    */
}
```



------

## Properties

| Name        | Description                                                  |
| ----------- | ------------------------------------------------------------ |
| IsStartable | `false` 를 반환하면, `true` 를 반환할 때 까지 이 시스템이 속한 시스템 그룹 전체가 기다립니다. |



## Protected Methods

| Name                                                         | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| OnInitialize()                                               | 이 시스템이 처음으로 초기화 될 때 실행되는 메소드입니다.     |
| OnInitializeAsync()                                          | 이 시스템이 처음으로 초기화 될 때 비동기로 실행되는 메소드입니다. |
| OnStartPresentation()                                        | 시스템 그룹의 모든 시스템들이 초기화되고 난 후, Presenation 이 시작하기 직전에 Unity 스레드에서 한번만 실행되는 메소드입니다. |
| BeforePresentation()                                         |                                                              |
| OnPresentation()                                             |                                                              |
| AfterPresentation()                                          |                                                              |
| OnDispose()                                                  | 이 시스템이 메모리에서 제거될 때 실행되는 메소드입니다.      |
| RequestSystem\<TA>(Action\<TA>)                              | 이 시스템이 다른 시스템의 인스턴스를 받아올 수 있도록하는 메소드입니다. 호출된 시스템은 정상적으로 등록된 시스템이라면 OnStartPresentation() 메소드 부터 반드시 존재합니다. 이 메소드는 반드시 OnInitialize(), 혹은 OnInitializeAsync() 메소드에서 실행되어야 하며, 이후, 혹은 다른 곳에서 호출해도 아무런 기능을 하지않고 메모리 누수를 야기합니다. |
| StartCoroutine(IEnumerator)                                  |                                                              |
| StartBackgroundCoroutine(IEnumerator)                        |                                                              |
| StopCoroutine([CoreRoutine](https://github.com/Syadeu/CoreSystem/wiki/CoreRoutine)) |                                                              |
| StopBackgroundCoroutine([CoreRoutine](https://github.com/Syadeu/CoreSystem/wiki/CoreRoutine)) |                                                              |

