_Namespace: Syadeu.Presentation.Entities_
```csharp
[DisplayName("Entity: UI Object Entity")]
public sealed class UIObjectEntity : EntityBase
```

모든 UI 객체들의 기본 Entity 입니다.

**Inheritance**: [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) -> UIObjectEntity  

## Overview

* UI 오브젝트들을 UnityEngine.Canvas 에 위치하도록 설계되었습니다.

## Remarks

이 Entity 는 RectTransform 을 가진 UnityEngine.UI 객체만 선언하여야 합니다. 다른 기능을 수행하는 Entity 는 ActorEntity, [ObjectEntity](https://github.com/Syadeu/CoreSystem/wiki/ObjectEntity) 를 참조하세요.

## Description

## Examples



------

