_Namespace: Syadeu.Presentation.Proxy_  
_File: [ClusterID.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/GameObjectProxy/ClusterID.cs)_

```csharp
[BurstCompile(CompileSynchronously = true)]
public readonly struct ClusterID : IEquatable<ClusterID>
```

[Cluster\<T>](https://github.com/Syadeu/CoreSystem/wiki/Cluster) 에 Translation 를 Key 값으로 등록한 Value의 클러스터내 주소를 가르키는 ID 입니다.

**Inheritance**: System.Object -> ClusterID  
**Implements**: IEquatable\<ClusterID>  

## Overview

* 이 구조체를 통해 등록한 [Cluster\<T>](https://github.com/Syadeu/CoreSystem/wiki/Cluster) 데이터를 업데이트하거나 제거할 수 있습니다.

## Remarks

## Description

## Examples



------

## Static Fields

| Name                 | Description |
| -------------------- | ----------- |
| `readonly` Empty     |             |
| `readonly` Requested |             |



## Private Fields

| Name                    | Description |
| ----------------------- | ----------- |
| `readonly` m_GroupIndex |             |
| `readonly` m_ItemIndex  |             |



## Internal Properties

| Name       | Description |
| ---------- | ----------- |
| GroupIndex |             |
| ItemIndex  |             |



## Methods

| Name              | Description |
| ----------------- | ----------- |
| Equals(ClusterID) |             |

