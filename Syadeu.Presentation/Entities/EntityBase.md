_Namespace: Syadeu.Presentation.Entities_
```csharp
public abstract class EntityBase : EntityDataBase, IEntity
```

EntitySystem 을 통해 생성하는(혹은 생성된) ProxyTransform 이 있는 엔티티입니다.

**Inheritance**: [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) -> EntityBase  
**Derived**: ObjectEntity, UIObjectEntity, ActorEntity  
**Implements**: [IEntity](https://github.com/Syadeu/CoreSystem/wiki/IEntity)  

## Overview

* 1

## Remarks

`class` 맴버, ReferenceType 선언을 그리 추천하고 싶지 않지만, 필요에 의해 선언이 내부에 되었다면, 해당 값을 복사하여 인스턴스를 만들기 위해 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).Copy() 를 `override` 하여 해당 값을 복사하여야합니다.

이 클래스를 상속받음으로서 새로운 오브젝트를 선언할 수 있습니다. 선언된 클래스는 [EntityDataList](https://github.com/Syadeu/CoreSystem/wiki/EntityDataList) 에 자동으로 타입이 등록되어 추가할 수 있게 됩니다.

## Description

## Examples



------

