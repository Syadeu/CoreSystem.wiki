_Namespace: Syadeu.Presentation.Entities_
```csharp
public sealed class ConvertedEntity : EntityBase
```

[EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem) 에 의해 컨버트된 UnityEngine.GameObject 입니다.

**Inheritance**: [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) -> ConvertedEntity  

## Overview

* 1

## Remarks

이 Entity 는 [GameObjectProxySystem](https://github.com/Syadeu/CoreSystem/wiki/GameObjectProxySystem) 에 의해 관리되지 않습니다. 즉 culling 및 객체 재사용이 되지않습니다. 컨버트 된 다음 해당 GameObject 에는 [ConvertedEntityComponent](https://github.com/Syadeu/CoreSystem/wiki/ConvertedEntityComponent) 가 새로 추가됩니다.

## Description

## Examples



------

