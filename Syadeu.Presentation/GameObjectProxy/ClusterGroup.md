_Namespace: Syadeu.Presentation.Proxy_  
_File: [ClusterGroup.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/GameObjectProxy/ClusterGroup.cs)_

```csharp
[BurstCompile(CompileSynchronously = true)]
internal unsafe struct ClusterGroup<T> : IDisposable
```

[Cluster\<T>](https://github.com/Syadeu/CoreSystem/wiki/Cluster) 의 하위 그룹입니다. 이 그룹부터 실제 배열 데이터가 담겨있습니다.

**Inheritance**: System.Object -> ClusterGroup\<T>  
**Implements**: IDisposable  

## Overview

* Burst 컴파일러를 통해 Unity.Jobs를 지원하도록 설계되었습니다.

## Remarks

## Description

## Examples



------

## Private Fields

| Name                                                  | Description |
| ----------------------------------------------------- | ----------- |
| `readonly` m_GroupIndex                               |             |
| `readonly` m_Translation                              |             |
| `readonly` m_IsCreated                                |             |
| `unsafe` [NativeDisableUnsafePtrRestriction] m_Buffer |             |
| m_Length                                              |             |



## Properties

| Name        | Description                                            |
| ----------- | ------------------------------------------------------ |
| this[int]   |                                                        |
| Length      |                                                        |
| Translation |                                                        |
| IsCreated   |                                                        |
| AABB        | [AABB](https://github.com/Syadeu/CoreSystem/wiki/AABB) |



## Methods

| Name                  | Description |
| --------------------- | ----------- |
| AsReadOnly(Allocator) |             |
| Add(in int)           |             |
| RemoveAt(in int)      |             |
| HasElementAt(int)     |             |

