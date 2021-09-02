_Namespace: Syadeu.Presentation_

```csharp
[PreferBinarySerialization] [CustomStaticSetting("Syadeu")]
public sealed class EntityDataList : StaticSettingEntity<EntityDataList>
```

Runtime, 혹은 EntityWindow 에서 데이터를 불러오기 위한 ScriptableObject 입니다.

**Inheritance**: [StaticSettingEntity\<T>](https://github.com/Syadeu/CoreSystem/wiki/StaticSettingEntity) -> EntityDataList  

## Overview

* [EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem) 에서 사용되는 모든 데이터를 저장합니다.
* 데이터를 불러오거나 저장할 수 있습니다.

## Remarks

[EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem) 에서 사용되는 모든 데이터가 여기서 로드되지만, 이 객체에서 직접 데이터 수정은 허용하지 않습니다. 상단 메뉴의 "CoreSystem/Edit Entity Data List" 로 EntityWindow 를 열어서 데이터를 수정하세요.

## Description

[[/Syadeu.Presentation/resources/EntityWindow_1.PNG]]

## Examples



------

