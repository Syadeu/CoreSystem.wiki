_Namespace: Syadeu.Collections_  
_File: [EntityID.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Collections/EntityID.cs)_

```csharp
public readonly struct EntityID : IValidation, IEmpty, IEquatable<EntityID>, IEquatable<InstanceID>, IEquatable<Hash>
```

[EntityData\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityData), [Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity) 의 인스턴스 8 bytes ID 입니다.

**Inheritance**: System.Object -> EntityID  
**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation), [IEmpty](https://github.com/Syadeu/CoreSystem/wiki/IEmpty), IEquatable\<T>  

## Overview

* [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값을 Entity 로 특정지어 Programmer 가 알아보기 쉽게 Wrapping 하는 struct 입니다.

## Remarks

EntityID 는 Programmer 가 알아보기 쉽도록 Hash 를 Wrapping 하는 struct 입니다. 이 ID 는 [InstanceID](https://github.com/Syadeu/CoreSystem/wiki/InstanceID) 로도 변환이 가능합니다.

연산보다 메모리의 크기가 중요한 부분에서는 8 bytes ulong [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값이 아닌 4 bytes uint 를 사용하는 [EntityShortID](https://github.com/Syadeu/CoreSystem/wiki/EntityShortID) 로도 Convert 될 수 있습니다. 

## Description

## Examples



------

