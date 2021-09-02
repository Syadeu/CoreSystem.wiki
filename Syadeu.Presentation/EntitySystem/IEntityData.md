_Namespace: Syadeu.Presentation_
```csharp
public interface IEntityData : IValidation
```

[EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem) 을 통해 생성(혹은 생성되지 않은 저장된 데이터)한 엔티티 구조의 제일 하단 객체입니다.

**Inheritance**: System.Object -> IEntityData  
**Derived**: [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase)  
**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation)

## Overview

* 1

## Remarks

`class` 맴버, ReferenceType 선언을 그리 추천하고 싶지 않지만, 필요에 의해 선언이 내부에 되었다면, 해당 값을 복사하여 인스턴스를 만들기 위해 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase).Copy() 메소드를 `override` 하여 해당 값을 복사하여야합니다.  

이 구현부의 직접 상속은 허용하지않습니다.  
오브젝트를 선언하고싶다면 선언할 목적에 맞게 [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase), [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase), [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase), DataObjectBase, ActionBase 를 상속하세요.

## Description

## Examples



------

