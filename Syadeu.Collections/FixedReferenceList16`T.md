_Namespace: Syadeu.Collections_
```csharp
public struct FixedReferenceList16<T> : IFixedReferenceList<T> where T : class, IObject
```

최대 16개의 [FixedReference](https://github.com/Syadeu/CoreSystem/wiki/FixedReference) 를 저장할 수 있는 Fixed List 입니다.

**Inheritance**: System.Object -> FixedReferenceList16\<T>  
**Implements**: [IFixedReferenceList\<T>](https://github.com/Syadeu/CoreSystem/wiki/IFixedReferenceList%60T)  

## Overview

* Stack 에 할당되어 사용될 수 있는 128 bytes (8 x 16) Fixed List 입니다.

## Remarks

## Description

## Examples



------

## Private Fields

| Name     | Description |
| -------- | ----------- |
| m_Hashes |             |



## Public Properties

| Name            | Description |
| --------------- | ----------- |
| Length          |             |
| this[int index] |             |



## Public Methods

| Name                                                         | Description |
| ------------------------------------------------------------ | ----------- |
| Clear()                                                      |             |
| Add([FixedReference\<T>](https://github.com/Syadeu/CoreSystem/wiki/FixedReference%60T)) |             |
| Add([Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash))  |             |
| Remove([FixedReference\<T>](https://github.com/Syadeu/CoreSystem/wiki/FixedReference%60T)) |             |
| Remove([Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash)) |             |
| RemoveAt(int)                                                |             |
| Contains([IFixedReference\<T>](https://github.com/Syadeu/CoreSystem/wiki/IFixedReference%60T)) |             |

