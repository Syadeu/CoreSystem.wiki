_Namespace: Syadeu.Collections_
```csharp
public struct FixedReference<T> : IFixedReference<T>, IEquatable<FixedReference<T>> where T : class, IObject
```

스크립트 상에서 인스턴스 객체를 참조하지 않고, 해당 객체 타입을 레퍼런스 할 수 있게 wrapping 합니다.

**Inheritance**: System.Object -> FixedReference\<T>  
**Implements**: [IFixedReference\<T>](https://github.com/Syadeu/CoreSystem/wiki/IFixedReference%60T), IEquatable\<T>  

## Overview

* Runtime 중에 사용되는 [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 입니다.

## Remarks

이 구조체는 Runtime 중에만 사용되어야 합니다. Editor 에서는 [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference) 를 참조하세요.

## Description

## Examples



------

## Private Fields

| Name   | Description |
| ------ | ----------- |
| m_Hash |             |



## Public Properties

| Name | Description |
| ---- | ----------- |
| Hash |             |



## Public Methods

| Name                    | Description |
| ----------------------- | ----------- |
| IsEmpty()               |             |
| IsValid()               |             |
| Equals(IFixedReference) |             |
| Equals(FixedReference)  |             |

