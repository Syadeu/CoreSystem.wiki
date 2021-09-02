_Namespace: Syadeu.Presentation_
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

## Examples



------

## Public Methods

| Name                               | Description                                                  |
| ---------------------------------- | ------------------------------------------------------------ |
| CreateEntity(in string, in float3) | 해당 이름을 가진 [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) (이름은 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).Name 입니다) 을 해당 월드 좌표에 생성합니다. |
| CreateEntity(in Hash, in float3)   | 해당 Hash 값의 EntityBase 를 생성합니다. Hash 는 [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 값으로 대체할 수 있습니다. |

