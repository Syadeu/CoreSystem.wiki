_Namespace: Syadeu.Collections_

```csharp
public interface IFixedReference : IValidation, IEmpty, IEquatable<IFixedReference>
```

스크립트 상에서 인스턴스 객체를 참조하지 않고, 해당 객체 타입을 레퍼런스 할 수 있게 wrapping 합니다.

**Derived**: [IFixedReference\<T>](https://github.com/Syadeu/CoreSystem/wiki/IFixedReference%60T), [FixedReference](https://github.com/Syadeu/CoreSystem/wiki/FixedReference)  
**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation), [IEmpty](https://github.com/Syadeu/CoreSystem/wiki/IEmpty), IEquatable\<IFixedReference>

## Overview

* 참조된 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 는 Json serialize 될때에는 [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값으로 저장됩니다.

## Remarks

직접 상속은 허용하지 않습니다. [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 를 참조하세요.

## Description

## Examples
