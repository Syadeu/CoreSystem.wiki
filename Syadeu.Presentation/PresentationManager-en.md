_Namespace: Syadeu.Presentation_  
_File: [PresentationManager.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/PresentationManager.cs)_

```csharp
[StaticManagerIntializeOnLoad]
public sealed class PresentationManager : StaticDataManager<PresentationManager>
```

Presentation system\'s initializer.

**Inheritance**: [StaticDataManager\<T>](https://github.com/Syadeu/CoreSystem/wiki/StaticDataManager) -> PresentationManager

## Overview

* Design the game\'s presentation to more efficient way.

## Remarks

Presentation system doesn\'t have an altered simulations. Presentation system is designated to "present" that already simulated by Unity more efficiently not simulating. It is not intended to design calculate higher mathematics like physics.

## Description

UnityEngine is OOP (Object Oriented Programing), that each GameObject has their own personality. Event if there is same function that sharing all crossing GameObject, they execute each function to each GameObject and that cause using unnecessary system\'s resources increased by number of GameObject.

Presentation system gives you alternative way. Combines OOP and DOP (Data Oriented Programing) in a half, using UnityEngine\'s core but the recycling all the UnityEngine.Object, and process same functions in the same time.

[GameObjectProxySystem](https://github.com/Syadeu/CoreSystem/wiki/GameObjectProxySystem) and [RecycleableMonobehaviour](https://github.com/Syadeu/CoreSystem/wiki/RecycleableMonoBehaviour) follows this architecture. In way of proxy pattern, using [EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem) recycles all the UnityEngine.Object. GameObjectProxySystem follows DOP architecture completely(Proxy\'s data will be stored inside of [NativeProxyData](https://github.com/Syadeu/CoreSystem/wiki/NativeProxyData) form of [ProxyTransformData](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransformData)), ensure UnityEngine and [EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem)\'s connectivity. Also, all the data calculations execute exactly when they needs, using Unity.Jobs, and Burst complier all functions are execute in parallel to improve.

프록시 시스템 내부에서는 RenderSystem 과 연결되어 화면상에 해당 [Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity) 가 보여지고 있는지 여부를 체크하여 프록시가 필요한지 아닌지를 판단하고, 자동으로 해당 Entity 에 프록시를 할당합니다. 사용자가 프록시를 컨트롤할 수 있도록 일종의 ID 인 [ProxyTransform](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransform) 을 반환합니다. 프록시 시스템은 매우 큰 데이터 chunk(50만+ 의 객체) 를 처리할 수 있도록 설계되었기에 각 프록시들을 Cluster analysis, 클러스터 분석 중 partitioning 을 사용한 [Cluster\<T>](https://github.com/Syadeu/CoreSystem/wiki/Cluster) 를 사용하여 정렬합니다.

아래는 Presentation System 의 Flow 를 다이어그램으로 설명합니다.

[[/Syadeu.Presentation/resources/presentationsystem-flow_1.png]]

PresentationManager 는 각 [PresentationSystemGroup\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemGroup) 에 대해 [CoreSystem](https://github.com/Syadeu/CoreSystem/wiki/CoreSystem) 의 Background 스레드로 연속적인 동기 작업을 수행합니다. 각 스레드의 현재 단계에 맞춰서 가장 느리게 완료되는 스레드에 맞춰 기다렸다가 다음 단계를 실행합니다. 예를 들어, OnPresentation() 과 OnPresentationAsync() 작업은 동시에 시작하고, 두 작업이 모두 끝날때까지 기다린 후 다음 단계인 AfterPresentation(), AfterPresentationAsync() 을 동시에 시작합니다. Presentation 시스템은 얼마나 효율적으로 작업을 3단계에 걸쳐 분산한 작업을 하느냐에 초점이 맞춰져있습니다. Unity.Jobs 와 같이 비동기 연산을 실행하고, 다음 사이클의 같은 지점전에 완료할 수 있도록 작업을 분산하여야 할 것 입니다. PresentationManager 는 지정한 위치에 도달할때까지 해당 작업을 완료하지 못하면 Unity 스레드의 자원으로 작업을 완료합니다(Unity.Jobs.[JobHandle](https://docs.unity3d.com/ScriptReference/Unity.Jobs.JobHandle.html).[Complete()](https://docs.unity3d.com/ScriptReference/Unity.Jobs.JobHandle.Complete.html) 를 참조하세요). 시스템 내에서 Unity.Jobs 를 사용하는 방법은 [PresentationSystemEntity\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity%60T) 를 참조하세요.

## Examples

There is no way to interact to system directly through PresentationManager. See [PresentationSystem\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystem), [PresentationSystemGroup\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemGroup).

------

## Internal Static Methods

| Name                                               | Description                                                  |
| -------------------------------------------------- | ------------------------------------------------------------ |
| RegisterSystem(Type, SceneReference, param Type[]) | Registering system.                                          |
| RegisterRequestSystem\<T, TA>(Action\<TA>)         | Execute RequestSystem\<TA>(System.Action\<TA>) that called from [PresentationSystemEntity\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity%60T) |



## Internal Methods

| Name                                                         | Description               |
| ------------------------------------------------------------ | ------------------------- |
| StartPresentation([Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash)) | Start presentation group. |
| StopPresentation([Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash)) | Stop presentation group.  |

