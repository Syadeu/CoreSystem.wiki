_Namespace: Syadeu.Presentation_  
_File: [EntityAcceptOnlyAttribute.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/EntitySystem/EntityAcceptOnlyAttribute.cs)_

```csharp
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false, Inherited = true)]
public sealed class EntityAcceptOnlyAttribute : Attribute
```

[EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 가 상속받을 수 있는 [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 를 제한 할 수 있는 System.Attribute 입니다.

**Inheritance**: System.Attribute -> EntityAcceptOnlyAttribute

## Overview

* [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 가 상속받을 수 있는 [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 를 제한 할 수 있습니다.

## Remarks

이 System.Attribute 는 [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 를 상속받는 `class` 에게만 선언되어야합니다. 다른 타입에 선언되어도 아무런 기능을 하지 않습니다.

## Description

## Examples



------

## Fields

| Name  | Description |
| ----- | ----------- |
| Types |             |



## Constructor

| Name                                     | Description |
| ---------------------------------------- | ----------- |
| EntityAcceptOnlyAttribute(params Type[]) |             |

