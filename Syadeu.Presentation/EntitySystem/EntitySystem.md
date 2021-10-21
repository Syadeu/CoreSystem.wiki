_Namespace: Syadeu.Presentation_  
_File: [EntitySystem.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/EntitySystem/EntitySystem.cs)_

```csharp
public sealed class EntitySystem : PresentationSystemEntity<EntitySystem>
```

[Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity) ([EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 를 상속받는) 와 [EntityData\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityData) ([EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 를 상속받는), [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 의 모든 인스턴스들의 매니저 시스템입니다.

**Inheritance**: [PresentationSystemEntity\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity) -> EntitySystem

## Overview

* UnityEngine.GameObject, 또는 UnityEngine.Object 들을 [GameObjectProxySystem](https://github.com/Syadeu/CoreSystem/wiki/GameObjectProxySystem) 을 통해 생성된 [ProxyTransform](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransform) 으로 효율적으로 관리할 수 있습니다.
* Json serialize 된 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 의 인스턴스를 생성할 수 있습니다.

## Remarks

EntitySystem 에서 Entity 와 관련된 모든 작업을 수행합니다. Entity 의 구현부인 [EntityDataProcessor](https://github.com/Syadeu/CoreSystem/wiki/EntityDataProcessor), [Attribute](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 의 구현부인 [AttributeProcessor](https://github.com/Syadeu/CoreSystem/wiki/AttributeProcessor) 및 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 의 인스턴스 생성, [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 와 [ProxyTransform](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransform) 과의 연결등 [GameObjectProxySystem](https://github.com/Syadeu/CoreSystem/wiki/GameObjectProxySystem) 의 상위 시스템이라 보아도 무방합니다.

EntitySystem 객체 지향 설계 (OOP) 방식을 따릅니다. 이는 사용자의 입장에서 더 쉽고 간편하게 시스템을 사용할 수 있게 위함인데, 사용자는 Presentation 시스템의 최종 딜리버리 형태인 [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase), [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase), [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase), DataObjectBase, ActionBase 를 상속받아 추가적으로 시스템을 확장해 나갈 수 있습니다.

## Description

EntitySystem 은 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 를 상속받는 모든 인스턴스 객체에 대해 관리합니다. [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 들은 기본적으로 전부 재사용을 염두하고 개발되어, Destroy call 요청되어도 실제로는 메모리상에서 유후 상태로 존재합니다. 이로 인해 각 객체들은 [Reference type](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/reference-types) 을 포함할 시, 객체 레벨에서 파괴되었을 때 이를 초기화하여 다음 객체가 정상적으로 활용할 수 있도록 하여야 할 것 입니다. [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 를 상속받는 모든 객체들은 메모리 풀로 돌아갈 시 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).OnReserve 를 수행하며, 실제 메모리에서 제거될 시에는 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).OnDestroy 를 수행합니다.

[EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 를 상속받는 모든 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 들에 대해, 만약 데이터 컴포넌트(IEntityComponent 를 참조하세요)를 가지고 있다면, 파괴하기전에 이를 수동으로 제거하거나 [INotifyComponent\<T>](https://github.com/Syadeu/CoreSystem/wiki/INotifyComponent) 를 통해 해당 Entity 가 컴포넌트를 가지고 있음을 선언하여야합니다. 모든 컴포넌트들이 제거되지 않고 Destroy call 요청을 할시에는 에러를 반환합니다.

## Examples



------

## Public Methods

| Name                                                         | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| CreateEntity(in string, in float3)                           | 해당 이름을 가진 [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) (이름은 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).Name 입니다) 의 인스턴트를 해당 월드 좌표에 생성합니다. |
| CreateEntity(in [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash), in float3) | 해당 [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값의 [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 의 인스턴트를 해당 월드 좌표에 생성합니다. [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 는 [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 값으로 대체할 수 있습니다. |
| CreateEntity(in string, in float3, in quaternion, in float3) | 해당 이름을 가진 [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) (이름은 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).Name 입니다) 의 인스턴트를 해당 월드 좌표에 생성합니다. |
| CreateEntity(in [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash), in float3, in quaternion, in float3) | 해당 [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값의 [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 를 해당 월드 좌표에 생성합니다. [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 는 [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 값으로 대체할 수 있습니다. |
| CreateObject([Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash)) | 해당 [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값의 [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 의 인스턴트를 생성합니다. [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 는 [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 값으로 대체할 수 있습니다. |
| CreateObject(string)                                         | 해당 이름을 가진 [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) (이름은 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).Name 입니다) 의 인스턴트를 생성합니다. [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 는 [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 값으로 대체할 수 있습니다. |
| CreateInstance\<T>(Reference\<T>)                            |                                                              |
| CreateInstance\<T>(IFixedReference\<T>)                      |                                                              |
| CreateInstance(Reference)                                    |                                                              |
| CreateInstance(IFixedReference)                              |                                                              |
| CreateInstance\<T>(IObject)                                  |                                                              |
| CreateInstance(IObject)                                      |                                                              |
| Convert(UnityEngine.GameObject)                              | 이미 생성된 UnityEngine.GameObject 를 EntitySystem 으로 편입시켜 [ConvertedEntity](https://github.com/Syadeu/CoreSystem/wiki/ConvertedEntity) 로 변환하여 반환합니다. |
| DestroyEntity([Entity](https://github.com/Syadeu/CoreSystem/wiki/Entity)\<[IEntity](https://github.com/Syadeu/CoreSystem/wiki/IEntity)>) | 해당 Entity 를 즉시 파괴합니다.                              |
| DestroyEntity([EntityData](https://github.com/Syadeu/CoreSystem/wiki/EntityData)\<[IEntityData](https://github.com/Syadeu/CoreSystem/wiki/IEntityData)>) | 해당 Entity 를 즉시 파괴합니다.                              |

