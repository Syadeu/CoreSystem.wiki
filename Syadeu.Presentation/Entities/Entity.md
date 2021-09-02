_Namespace: Syadeu.Presentation.Entities_
```csharp
[Serializable, StructLayout(LayoutKind.Sequential)]
public readonly struct Entity<T> : IValidation, IEquatable<Entity<T>>, IEquatable<Hash> where T : class, IEntity
```

사용자가 [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 를 좀 더 안전하게 접근할 수 있도록하는 wrapper 구조체 입니다.

이 `struct` 는 이미 생성된 엔티티만 담습니다. Raw 데이터 접근은 허용하지 않습니다.

**Inheritance**: System.Object -> Entity\<T>  
**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation), IEquatable\<Entity\<T>>, IEquatable\<Hash>  

## Overview

* [ITransform](https://github.com/Syadeu/CoreSystem/wiki/ITransform) 이 있는 [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 를 wrapping 할 수 있는 구조체입니다.

## Remarks

[IEntity](https://github.com/Syadeu/CoreSystem/wiki/IEntity), [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 를 상속받는 타입이라면 얼마든지 해당 타입으로 형변환이 가능합니다. [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 는 [EntityData\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityData) 를 참조하세요. 형변환은 [EntityExtensionMethods](https://github.com/Syadeu/CoreSystem/wiki/EntityExtensionMethods) 를 참조하세요.

## Description

## Examples



------

