_Namespace: Syadeu.Presentation_  
_File: [PresentationSystem.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/PresentationSystem.cs)_

```csharp
public struct PresentationSystem<T> : IValidation, IDisposable, IEquatable<PresentationSystem<T>> where T : PresentationSystemEntity
```

등록한 프레젠테이션 시스템을 받아오기 위한 `struct` 입니다.

**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation), IDisposable, IEquatable<PresentationSystem\<T>>

## Overview

* Presentation 시스템 외부에서 시스템을 쉽게 참조할 수 있습니다.

## Remarks

이 구조체로 시스템을 받아오려면 먼저 시스템을 선언하고, 그룹에 등록하여야 합니다. 시스템을 선언하는 방법은 [PresentationSystemEntity\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity%60T) 를 참조하세요.

## Description

## Examples

아래는 Presentation 시스템 외부에서 [EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem) 을 참조하는 방법에 대해 설명합니다.

```csharp
public void TestMethod()
{
    // 기본 시스템 그룹에 속한 EntitySystem 은 게임이 시작하는 동시에 초기화됩니다.
    // 하지만 확실하게 인스턴스가 생성되었는지 확인이 어려운
    // UnityEngine.Monobehaviour.Awake() 메소드 등에서
    // 호출이 이루어질때에는 목표 시스템의 인스턴스가 생성되어
    // 정상적으로 작동 중인지를 체크해야됩니다.
    if (!PresentationSystem<EntitySystem>.IsValid()) return;
    
    // 목표 시스템의 인스턴스를 가져옵니다.
    EntitySystem entitySystem = PresentationSystem<EntitySystem>.System;
}
```



------

## Static Members

| Name | Description     |
| ---- | --------------- |
| Null | Null 값 입니다. |



## Static Properties

| Name        | Description                 |
| ----------- | --------------------------- |
| SystemGroup | 이 시스템의 그룹입니다.     |
| System      | 이 시스템의 인스턴스입니다. |



## Static Methods

| Name         | Description                                                  |
| ------------ | ------------------------------------------------------------ |
| IsValid()    | 이 시스템의 인스턴스가 생성되었는지 (실행 중인지) 반환합니다. |
| GetAwaiter() | 이 시스템의 인스턴스가 생성될때까지 기다리는 ICustomYieldAwaiter 를 반환합니다. 이 `interface` 는 Unity 의 Coroutine이 아닌 CoreSystem 의 [CoreRoutine](https://github.com/Syadeu/CoreSystem/wiki/CoreRoutine) 을 타겟으로 개발되었습니다. |



## Methods

| Name                           | Description                                      |
| ------------------------------ | ------------------------------------------------ |
| Equals(PresentationSystem\<T>) | 두 시스템이 같은 시스템을 가르키는지 반환합니다. |

