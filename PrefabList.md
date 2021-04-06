_Namespace: Syadeu.Mono_

```csharp
public sealed class PrefabList : StaticSettingEntity<PrefabList>
```

**Inheritance**: [StaticSettingEntity\<T>](https://github.com/Syadeu/CoreSystem/wiki/StaticSettingEntity) -> PrefabList

## Overview

* [PrefabManager](https://github.com/Syadeu/CoreSystem/wiki/PrefabManager) 에서 사용할 프리팹에 대한 설정을 담을 수 있습니다.

## Remarks

이 객체는 유니티 에셋 형태로 /Assets/Resources/Syadeu/ 폴더에 저장되며, [PrefabManager](https://github.com/Syadeu/CoreSystem/wiki/PrefabManager) 에서만 사용됩니다.

## Description

## Examples

아래는 간단하게, 아무런 스크립트도 부착하지않은 프리팹을 풀링 시스템에 편입하는 방법에 대해 설명합니다.

```c#
using UnityEngine;
using Syadeu.Mono;

public void PrefabPullingTest()
{
    // PrefabList내 프리팹 리스트의 0번째 인덱스는 아무것도 달리지않은 오브젝트라 가정하고,
    // 해당 프리팹을 풀링 시스템으로 편입시키기 위해, PrefabManager는 해당 프리팹 최상단에
    // ManagedRecycleObject 컴포넌트를 부착하여 반환합니다.
    RecycleableMonobehaviour recycleObj = PrefabManager.GetRecycleObject(0);
    
    // 사용이 끝나면, 사용이 끝남을 선언하여야합니다.
    // 선언 후에는 유후 인스턴스가 되어 다른 요청이 있을때 반환합니다.
    recycleObj.Terminate();
    
    // Terminated 된 인스턴스들을 강제로 방출합니다.
    // PrefabList 에서 방출 타이머 설정을 하지않았다면 이 메소드 호출이 필요하지만,
    // 설정되있다면 굳이 필요하지 않습니다.
    PrefabManager.ReleaseTerminatedObjects();
}
```

------

