_Namespace: Syadeu.Presentation.Events_
```csharp
public abstract class SynchronizedEvent<TEvent> : SynchronizedEventBase where TEvent : SynchronizedEvent<TEvent>, new()
```

[EventSystem](https://github.com/Syadeu/CoreSystem/wiki/EventSystem) 에서 호출되는 이벤트를 작성할 수 있는 기본 `abstract class` 입니다.

**Inheritance**: [SynchronizedEventBase](https://github.com/Syadeu/CoreSystem/wiki/SynchronizedEventBase) -> SynchronizedEvent\<TEvent>  
**Derived**: [OnTransformChangedEvent](https://github.com/Syadeu/CoreSystem/wiki/OnTransformChangedEvent), [OnMoveStateChangedEvent](https://github.com/Syadeu/CoreSystem/wiki/OnMoveStateChangedEvent),  [OnEntityVisibleEvent](https://github.com/Syadeu/CoreSystem/wiki/OnEntityVisibleEvent), [OnEntityInvisibleEvent](https://github.com/Syadeu/CoreSystem/wiki/OnEntityInvisibleEvent), [EntityTriggerBoundEvent](https://github.com/Syadeu/CoreSystem/wiki/EntityTriggerBoundEvent)

## Overview

* 사용자가 직접 Event 타입을 선언할 수 있습니다.
* 선언된 이벤트는 [EventSystem](https://github.com/Syadeu/CoreSystem/wiki/EventSystem) 을 통해 Post 될 수 있습니다.
* 스레드 상관없이 어디서 이벤트를 Post 하던, 이벤트 실행은 무조건 이 시스템이 속한 [PresentationSystemGroup\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemGroup) 내 OnPresentation() 에서 실행됩니다.

## Remarks

## Description

## Examples



------

## Protected Properties

| Name         | Description |
| ------------ | ----------- |
| EntitySystem |             |



## Internal Methods

| Name                                | Description |
| ----------------------------------- | ----------- |
| AddEvent(System.Action\<TEvent>)    |             |
| RemoveEvent(System.Action\<TEvent>) |             |
| InternalPost()                      |             |
| InternalTerminate()                 |             |



## Static Methods

| Name      | Description |
| --------- | ----------- |
| Dequeue() |             |



## Protected Methods

| Name          | Description |
| ------------- | ----------- |
| OnTerminate() |             |

