_Namespace: Syadeu.Presentation_

```csharp
[Serializable]
public struct Reference : IReference, IEquatable<Reference>
```

[ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 를 상속받는 모든 객체들의 원본을 안전하게 참조하기 위한 구조체입니다.

**Implements**: [IReference](https://github.com/Syadeu/CoreSystem/wiki/IReference), IEquatable\<Reference>

## Overview

* Entity Window의 Inspector view에서 타겟 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 를 할당 할 수 있습니다.
* 참조된 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 는 Json serialize 될때에는 [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값으로 저장됩니다.

## Remarks

## Description

## Examples



------

_Namespace: Syadeu.Presentation_

```csharp
[Serializable]
public struct Reference<T> : IReference<T>, IEquatable<Reference<T>> where T : ObjectBase
```

[ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 를 상속받는 모든 객체들의 원본을 안전하게 참조하기 위한 구조체입니다.

**Implements**: [IReference\<T>](https://github.com/Syadeu/CoreSystem/wiki/IReference), IEquatable\<Reference\<T>>

## Overview

* Entity Window의 Inspector view에서 타겟 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 를 할당 할 수 있습니다.
* 참조된 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 는 Json serialize 될때에는 [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash) 값으로 저장됩니다.

## Remarks

## Description

## Examples



------

