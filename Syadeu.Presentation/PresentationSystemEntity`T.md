_Namespace: Syadeu.Presentation_

```csharp
public abstract class PresentationSystemEntity<T> : PresentationSystemEntity where T : PresentationSystemEntity
```

[PresentationManager](https://github.com/Syadeu/CoreSystem/wiki/PresentationManager) 에서 수행할 시스템의 Entity 클래스입니다.

인스턴스를 생성하여 인스턴스 값으로만 작동하도록 제작되었습니다.

`static` 값이 있으면 Dispose를 `override` 하여 해당 값을 초기화하세요.
C#에서는 클래스가 소멸해도 해당 인스턴스의 `static` 필드, `Property` 값은 메모리에서 해제되지 않습니다.

**Inheritance**: [PresentationSystemEntity](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity) -> PresentationSystemEntity\<T>  
**Derived**: EntitySystem, EntityBoundSystem, EntityRaycastSystem, EventSystem,  GameObjectProxySystem, DataContainerSystem, MapSystem, GridSystem, RenderSystem, SceneSystem

## Overview

* 1

## Remarks

## Description

## Examples



------

