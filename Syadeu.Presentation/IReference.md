_Namespace: Syadeu.Presentation_

```csharp
[JsonConverter(typeof(ReferenceJsonConverter)), RequireImplementors]
public interface IReference : IValidation, IEquatable<IReference>
```

Inspector, 혹은 스크립트 상에서 인스턴스 객체를 참조하지 않고, 해당 객체 타입을 레퍼런스 할 수 있게 wrapping 합니다.

**Derived**: IReference\<T>, Reference, Reference\<T>  
**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation), IEquatable\<IReference>

## Overview

* .

## Remarks

## Description

## Examples



------

_Namespace: Syadeu.Presentation_

```csharp
public interface IReference<T> : IReference, IEquatable<IReference<T>> where T : ObjectBase
```

Inspector, 혹은 스크립트 상에서 인스턴스 객체를 참조하지 않고, 해당 객체 타입을 레퍼런스 할 수 있게 wrapping 합니다.

**Derived**: Reference\<T>  
**Implements**: IReference, IEquatable<IReference\<T>>

## Overview

* .

## Remarks

## Description

## Examples



------

