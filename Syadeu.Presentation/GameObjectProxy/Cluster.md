_Namespace: Syadeu.Presentation.Proxy_
```csharp
[BurstCompile(CompileSynchronously = true)]
[NativeContainer]
internal unsafe struct Cluster<T> : IDisposable
```

Translation 값을 기준으로 그룹을 정의하는 새로운 방법의 Cluster Data Structure입니다.

**Inheritance**: System.Object -> Cluster\<T>  
**Implements**: IDisposable  

## Overview

* 키 값으로 Translation 를 사용하여 데이터 분산 정렬을 합니다.  
* float3(15, 15, 15) 단위로 데이터를 그룹으로 묶어 검색시 더 빠르게 검색하도록 개발되었습니다.  

## Remarks

`unsafe` 로 구현되었기에 딜리버리에는 포함하지 않는 구조체입니다. 안전을 위해 내부 시스템에서만 사용합니다. [GameObjectProxySystem](https://github.com/Syadeu/CoreSystem/wiki/GameObjectProxySystem) 을 참조하세요.

## Description

## Examples



------

