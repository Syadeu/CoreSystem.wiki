_Namespace: Syadeu.Presentation.Proxy_  
_File: [NativeProxyData.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/GameObjectProxy/NativeProxyData.cs)_

```csharp
[NativeContainer, StructLayout(LayoutKind.Sequential)]
unsafe internal struct NativeProxyData : IDisposable
```

프록시 데이터 ([ProxyTransformData](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransformData)) 들을 보다 효과적으로 관리하기 위해 설계된 구조체입니다.

**Inheritance**: System.Object -> NativeProxyData  
**Implements**: IDisposable  

## Overview

* 1

## Remarks

## Description

## Examples



------

## Public Static Fields

| Name            | Description |
| --------------- | ----------- |
| `readonly` Null |             |



## Private Fields

| Name                                                      | Description |
| --------------------------------------------------------- | ----------- |
| `unsafe` [NativeDisableUnsafePtrRestriction] m_UnsafeList |             |
| m_AllocatorLabel                                          |             |



## Public Fields

| Name                                                         | Description |
| ------------------------------------------------------------ | ----------- |
| `EditorOnly` m_Safety                                        |             |
| `EditorOnly` [NativeSetClassTypeToNullOnSchedule] m_DisposeSentinel |             |



## Properties

| Name      | Description |
| --------- | ----------- |
| this[int] |             |
| List      |             |



## Methods

| Name                                                         | Description |
| ------------------------------------------------------------ | ----------- |
| Dispose()                                                    |             |
| Add(PrefabReference, float3, quaternion, float3, bool, float3, float3) |             |
| Remove([ProxyTransform](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransform)) |             |
| Clear()                                                      |             |
| ElementAt(int)                                               |             |
| GetActiveData(Allocator)                                     |             |
| `obsolete` For(System.Action\<[ProxyTransform](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransform)>) |             |

