_Namespace: Syadeu.Presentation_

```csharp
[JsonConverter(typeof(ReferenceJsonConverter)), RequireImplementors]
public interface IReference : IValidation, IEquatable<IReference>
```

Inspector, 혹은 스크립트 상에서 인스턴스 객체를 참조하지 않고, 해당 객체 타입을 레퍼런스 할 수 있게 wrapping 합니다.

**Derived**: IReference\<T>, [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference), Reference\<T>  
**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation), IEquatable\<IReference>

## Overview

* 참조된 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 는 Json serialize 될때에는 [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값으로 저장됩니다.

## Remarks

직접 상속은 허용하지 않습니다. [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 를 참조하세요.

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

* 참조된 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 는 Json serialize 될때에는 [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값으로 저장됩니다.

## Remarks

직접 상속은 허용하지 않습니다. [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 를 참조하세요.

## Description

## Examples



------

