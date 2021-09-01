_Namespace: Syadeu.Presentation.Entities_
```csharp
public interface IEntity : IEntityData
```

간단한 설명

**Inheritance**: System.Object -> IEntity  
**Derived**: [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase)  
**Implements**: [IEntityData](https://github.com/Syadeu/CoreSystem/wiki/IEntityData)  

## Overview

* 1

## Remarks

`class` 맴버, ReferenceType 선언을 그리 추천하고 싶지 않지만, 필요에 의해 선언이 내부에 되었다면, 해당 값을 복사하여 인스턴스를 만들기 위해 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).Copy() 를 `override` 하여 해당 값을 복사하여야합니다.

이 인터페이스의 직접 상속은 허용하지않습니다. 오브젝트를 선언하고싶다면 [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 를 상속하세요.

## Description

## Examples



------

