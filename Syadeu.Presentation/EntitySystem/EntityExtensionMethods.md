_Namespace: Syadeu.Presentation_  
_File: [EntityExtensionMethods.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/EntitySystem/EntityExtensionMethods.cs)_

```csharp
public static class EntityExtensionMethods
```

[Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity) , [EntityData\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityData) 에 대한 추가적인 도움을 주는 메소드를 담는 `static class` 입니다.

**Inheritance**: System.Object -> EntityExtensionMethods  

## Overview

* 1

## Remarks

## Description

## Examples



------

## Static Methods

| Name                                                         | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| As<T, TA>(this [EntityData\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityData)) | 이 [EntityData\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityData) 를 TA 로 캐스팅합니다. |
| As<T, TA>(this [Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity)) | 이 [Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity) 를 TA 로 캐스팅합니다. |
| TryAsReference\<T>(this T, out [EntityData\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityData)) | [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 를 상속받는 인스턴스를 레퍼런스 형식으로 변환하여 반환합니다. 만약 해당 인스턴스가 유효하지 않다면 `false` 를 반환합니다. |
| AsReference\<T>(this T)                                      | [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 를 상속받는 인스턴스를 레퍼런스 형식으로 변환하여 반환합니다. |
| AsReference\<T, TA>(this T)                                  | [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 를 상속받는 인스턴스를 TA 레퍼런스 형식으로 캐스팅하여 반환합니다. |

