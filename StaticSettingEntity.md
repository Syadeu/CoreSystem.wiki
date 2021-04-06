_Namespace: Syadeu_
```csharp
#if UNITY_EDITOR
[InitializeOnLoad]
#endif
public abstract class StaticSettingEntity<T> : SettingEntity, IStaticSetting where T : ScriptableObject, IStaticSetting
```

모든 싱글톤 [ScriptableObject](https://docs.unity3d.com/ScriptReference/ScriptableObject.html) 들의 기본 `abstract class` 입니다.

**Inheritance**: [SettingEntity](https://github.com/Syadeu/CoreSystem/wiki/SettingEntity) -> StaticSettingEntity 

**Implements**: [IStaticSetting](https://github.com/Syadeu/CoreSystem/wiki/IStaticSetting)

## Overview

## Remarks

## Description

## Examples

```c#
using Syadeu;
#if UNITY_EDITOR
using UnityEditor;
#endif

// 사용자가 설정한 폴더내에 저장합니다.
// 경로는 /Assets/Resources/ 부터 시작합니다.
[CustomStaticSetting("Syadeu/SettingFolder")]
public sealed class TestSetting : StaticSettingEntity<CreatureList>
{
#if UNITY_EDITOR
    [MenuItem("Syadeu/Edit TestSetting")]
    public static void MenuItem()
    {
        Selection.activeObject = Instance;
        EditorApplication.ExecuteMenuItem("Window/General/Inspector");
    }
#endif
}
```



------

