_Namespace: Syadeu.Collections_

```csharp
public interface IFixedReference<T> : IFixedReference where T : class, IObject
```

스크립트 상에서 인스턴스 객체를 참조하지 않고, 해당 객체 타입을 레퍼런스 할 수 있게 wrapping 합니다.

**Derived**: [FixedReference\<T>](https://github.com/Syadeu/CoreSystem/wiki/FixedReference%60T)  
**Implements**: [IFixedReference](https://github.com/Syadeu/CoreSystem/wiki/IFixedReference)

## Overview

* 참조된 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 는 Json serialize 될때에는 [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값으로 저장됩니다.

## Remarks

직접 상속은 허용하지 않습니다. Reference 를 참조하세요.

## Description

## Examples



------

