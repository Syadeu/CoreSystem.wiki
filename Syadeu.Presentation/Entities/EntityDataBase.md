_Namespace: Syadeu.Presentation.Entities_
```csharp
public abstract class EntityDataBase : ObjectBase, IEntityData
```

[EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem) 을 통해 생성(혹은 생성되지 않은 저장된 데이터)한 Entity 구조의 제일 하단 객체입니다.

**Inheritance**: [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) -> EntityDataBase  
**Derived**: [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase)  
**Implements**: [IEntityData](https://github.com/Syadeu/CoreSystem/wiki/IEntityData)  

## Overview

* 1

## Remarks

이 `abstract` 를 상속받음으로서 새로운 Entity 계층 구조를 작성할 수 있습니다.

`class` 맴버 선언을 그리 추천하고 싶지 않지만, 필요에 의해 선언이 내부에 되었다면, 해당 값을 복사하여 인스턴스를 만들기 위해 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).Copy() 를 `override` 하여 해당 값을 복사하여야합니다.

## Description

## Examples



------

