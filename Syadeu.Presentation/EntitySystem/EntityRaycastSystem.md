_Namespace: Syadeu.Presentation_  
_File: [EntityRaycastSystem.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/EntitySystem/EntityRaycastSystem.cs)_

```csharp
public sealed class EntityRaycastSystem : PresentationSystemEntity<EntityRaycastSystem>
```

Raycast를 통해 [TriggerBoundAttribute](https://github.com/Syadeu/CoreSystem/wiki/TriggerBoundAttribute) 를 가진 [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 를 검출 할 수 있는 시스템입니다.

**Inheritance**: [PresentationSystemEntity\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity%60T) -> EntityRaycastSystem

## Overview

* UnityEngine.Physics 를 통해 Raycasting 하지않습니다. [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 의 [AABB](https://github.com/Syadeu/CoreSystem/wiki/AABB) 를 참조하여 캐스팅합니다.

## Remarks

## Description

## Examples



------

## Methods

| Name       | Description |
| ---------- | ----------- |
| Raycast    |             |
| RaycastAll |             |

