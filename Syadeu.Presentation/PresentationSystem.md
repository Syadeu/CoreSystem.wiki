_Namespace: Syadeu.Presentation_

```csharp
public struct PresentationSystem<T> : IValidation, IDisposable, IEquatable<PresentationSystem<T>> where T : PresentationSystemEntity
```

등록한 프레젠테이션 시스템을 받아오기 위한 `struct` 입니다.

**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation), IDisposable, IEquatable<PresentationSystem\<T>>

## Overview

* Presentation 시스템 외부에서 시스템을 쉽게 참조할 수 있습니다.

## Remarks

## Description

## Examples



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

