_Namespace: Syadeu.Presentation.Components_
```csharp
unsafe internal sealed class EntityComponentSystem : PresentationSystemEntity<EntityComponentSystem>, INotifySystemModule<EntityNotifiedComponentModule>
```

[EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 를 상속받는 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 들의 컴포넌트를 관리하는 시스템입니다.

**Inheritance**: [PresentationSystemEntity\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity) -> EntityComponentSystem  
**Implements**: INotifySystemModule\<T>  

## Overview

* 1

## Remarks

컴포넌트는 Dispose 패턴을 따르며, IDisposable 구현부를 컴포넌트가 상속받고 있으면 체크하여 해당 컴포넌트가 제거될 시 수행됩니다. INotifyComponent\<T> 를 통해 상속받는 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 가 지정된 부모가 파괴될 시 같이 파괴되도록 수행할 수 있습니다.

## Description

사용자는 직접 이 시스템을 통하여 컴포넌트 관련 작업을 수행하는 것이 아닌, EntityData\<T>.AddComponent\<TComponent>(in TComponent) 등과 같은 간접 메소드를 통해 작업을 수행할 수 있습니다. 자세한 기능은 EntityData\<T> 를 참조하세요.

## Examples



------

