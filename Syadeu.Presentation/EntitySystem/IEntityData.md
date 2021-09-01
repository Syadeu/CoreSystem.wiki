_Namespace: Syadeu.Presentation_
```csharp
public interface IEntityData : IValidation
```

EntitySystem 을 통해 생성(혹은 생성되지 않은 저장된 데이터)한 엔티티 구조의 제일 하단 객체입니다.

**Inheritance**: System.Object -> IEntityData  
**Derived**: EntityDataBase  
**Implements**: IValidation

## Overview

* 1

## Remarks

`class` 맴버 선언을 그리 추천하고 싶지 않지만, 필요에 의해 선언이 내부에 되었다면, 해당 값을 복사하여 인스턴스를 만들기 위해 ObjectBase.Copy() 메소드를 `override` 하여 해당 값을 복사하여야합니다.  

이 인터페이스의 직접 상속은 허용하지않습니다.  
오브젝트를 선언하고싶다면 EntityDataBase 를 상속하세요.

## Description

## Examples



------

