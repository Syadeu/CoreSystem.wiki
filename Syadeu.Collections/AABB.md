_Namespace: Syadeu.Collections_
```csharp
[BurstCompile(CompileSynchronously = true, DisableSafetyChecks = true)]
[StructLayout(LayoutKind.Sequential)]
[JsonConverter(typeof(AABBJsonConverter))]
public struct AABB
```

간단한 설명

**Inheritance**: System.Object -> AABB  
**Implements**: IEquatable\<T>  

## Overview

* 1

## Remarks

## Description

## Examples



------

## Static Fields

| Name | Description |
| ---- | ----------- |
| Zero |             |



## Properties

| Name    | Description |
| ------- | ----------- |
| center  |             |
| size    |             |
| extents |             |
| min     |             |
| max     |             |



## Methods

| Name                                  | Description |
| ------------------------------------- | ----------- |
| SetMinMax(float3, float3)             |             |
| Contains(float3)                      |             |
| Intersect(Ray)                        |             |
| Intersect(Ray, out float)             |             |
| Intersect(Ray, out float, out float3) |             |
| Intersect(AABB)                       |             |
| Encapsulate(float3)                   |             |
| Encapsulate(AABB)                     |             |
| Rotation(in quaternion, in float3)    |             |
| GetVertices(Allocator)                |             |
| GetVertices(NativeArray\<float3>)     |             |

