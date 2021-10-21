_Namespace: Syadeu.Collections_
```csharp
[Serializable] [JsonConverter(typeof(Converters.HashJsonConverter))]
public struct Hash : IEquatable<Hash>
```

다양한 알고리듬으로 연산한 ulong 8 bytes 값을 담는 구조체입니다.

**Inheritance**: System.Object -> TestClass  
**Derived**: asdasd  
**Implements**: IStaticMonoManager  

## Overview

* 1

## Remarks

## Description

## Examples



------

## Static Fields

| Name  | Description |
| ----- | ----------- |
| Empty |             |



## Static Methods

| Name                                           | Description |
| ---------------------------------------------- | ----------- |
| NewHash(Algorithm)                             |             |
| NewHash(string, Algorithm = Algorithm.Default) |             |



## Methods

| Name           | Description |
| -------------- | ----------- |
| IsEmpty()      |             |
| Equals(Hash)   |             |
| Equals(object) |             |
| GetHashCode()  |             |
| ToString()     |             |

