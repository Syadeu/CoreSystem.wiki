_Namespace: Syadeu.Presentation.Proxy_
```csharp
public interface ITransform : IEquatable<ITransform>
```

[Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity) 의 Transformation 입니다.

직접 상속은 허용하지 않습니다.

**Inheritance**: System.Object -> ITransform  
**Derived**: [IProxyTransform](https://github.com/Syadeu/CoreSystem/wiki/IProxyTransform), [IUnityTransform](https://github.com/Syadeu/CoreSystem/wiki/IUnityTransform)  
**Implements**: IEquatable\<ITransform>  

## Overview

* 모든 Transformation 타입을 수용하도록 설계되었습니다.

## Remarks

[EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem).Convert(UnityEngine.GameObject) 를 통해 컨버트된 GameObject Entity([ConvertedEntity](https://github.com/Syadeu/CoreSystem/wiki/ConvertedEntity))도 사용 할 수 있도록 고안되어 설계되었습니다. 이 구현부는 [IUnityTransform](https://github.com/Syadeu/CoreSystem/wiki/IUnityTransform), [IProxyTransform](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransform) 에서 사용되어집니다.

## Description

## Examples



------

## Properties

| Name               | Description                                            |
| ------------------ | ------------------------------------------------------ |
| position           |                                                        |
| rotation           |                                                        |
| eulerAngles        |                                                        |
| scale              |                                                        |
| right              |                                                        |
| up                 |                                                        |
| forward            |                                                        |
| localToWorldMatrix |                                                        |
| worldToLocalMatrix |                                                        |
| aabb               | [AABB](https://github.com/Syadeu/CoreSystem/wiki/AABB) |



## Methods

| Name    | Description |
| ------- | ----------- |
| Destroy |             |

