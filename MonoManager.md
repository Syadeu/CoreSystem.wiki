_Namespace: Syadeu_
```csharp
public abstract class MonoManager<T> : ManagerEntity, IStaticMonoManager where T : Component, IStaticMonoManager
```

**Inheritance**: [ManagerEntity](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity) -> MonoManager\<T>  
**Implements**: [IStaticMonoManager](https://github.com/Syadeu/CoreSystem/wiki/IStaticMonoManager)  

## Overview
* 사용자가 모노스크립트내, 설정값이나 씬마다 유동적으로 배치 할 수 있는 싱글톤 객체를 만들 수 있습니다. 
* [StaticManager](https://github.com/Syadeu/CoreSystem/wiki/StaticManager)와 기능과 작동부는 거의 같지만, MonoManager는 초기화 함수가 Awake에서 작동한다는 점이 가장 다릅니다. 

## Remarks
MonoManager는 게임 전역에서 사용되지않거나, 해당 씬에서만 사용되어야되는 싱글톤 객체를 만들기 위한 abstract class 입니다.  

[StaticManager](https://github.com/Syadeu/CoreSystem/wiki/StaticManager)와 동일한 override Property이 존재하고, `override bool ManualInitialize = true`로 `void Awake()` 함수에서 자동으로 초기화 되는 것이 아닌, 사용자가 초기화 타이밍을 결정 할 수 있는 것이 가장 큰 차이점이라고 말할 수 있습니다.  

Override로 [StaticManager](https://github.com/Syadeu/CoreSystem/wiki/StaticManager)와 유사하게 만들 수 있지만, `Instance` 변수에 접근시 싱글톤이 즉시 생성되는 것이 아니기에 이 점을 유의하여야됩니다. 

## Description

## Examples

아래는 간단한 MonoManager를 만드는 방법에 대해 설명합니다.

```c#
public sealed class TestMonoManager : MonoManager<TestMonoManager>
{
    // 기본값은 null 입니다.
    public override string DisplayName => "IMTESTMONO";
    
    // 기본값은 false 입니다.
    public override bool DontDestory => false;
    
    // 기본값은 false 입니다.
    public override bool HideInHierarchy => false;
    
    // 이 매니저가 Awake 함수에서 Initialize 함수를 호출할 것인지를 설정합니다.
    // 기본값은 false 입니다.
    public override bool ManualInitialize => false;
    
    public string m_UserStringValue = null;
    public int m_UserIntValue = 0;
    
    protected override void Awake()
    {
        Debug.Log($"1. Has Instance = {HasInstance}\n1. Is Initialized = {Initialized}");
        // 이 base.Awake()를 절때 지우면 안됩니다.
        base.Awake();
        Debug.Log($"2. Has Instance = {HasInstance}\n2. Is Initialized = {Initialized}");
    }
    public override void OnInitialize()
    {
        Debug.Log("Initialized");
    }
    public override void OnStart()
    {
        Debug.Log("Started");
    }
    
    // Expected Log
    //
    // 1. Has Instance = false
    // 1. Is Initialized = false
    // Initialized
    // Started
    // 2. Has Instance = true
    // 2. Is Initialized = true
}
```



------

## Protected Static Properties

| Name   | Description                                                  |
| :----- | ------------------------------------------------------------ |
| System | [CoreSystem](https://github.com/Syadeu/CoreSystem/wiki/CoreSystem) 의 인스턴스입니다. |



## Static Properties

| Name        | Description                      |
| :---------- | -------------------------------- |
| Initialized | 이 매니저가 초기화되었나요?      |
| HasInstance | 이 매니저가 싱글톤을 갖고있나요? |
| Instance    | 이 매니저의 싱글톤입니다.        |



## Properties

| Name             | Description                                                  |
| :--------------- | ------------------------------------------------------------ |
| Flag             | 이 매니저의 내부 [SystemFlag](https://github.com/Syadeu/CoreSystem/wiki/SystemFlag) 입니다. |
| DisplayName      | Hierarchy에서 표시될 이름을 설정합니다. 런타임에 아무런 영향을 주지 않습니다. |
| DontDestroy      | 씬이 전환되어도 파괴되지 않을 것인지를 설정합니다.           |
| HideInHierarchy  | Hierarchy에 표시될지를 설정합니다. 빌드에서는 아무런 기능을 하지 않습니다. |
| ManualInitialize | 사용자에 의해 수동으로 초기화 할지를 설정합니다.<br />StaticManager를 상속받고 있으면 값은 무조건 `false`이며 `override` 될 수 없습니다. |



## Static Methods

| Name          | Description                                               |
| :------------ | --------------------------------------------------------- |
| ThreadAwaiter | 해당 시간만큼 이 메소드가 실행된 스레드를 `sleep` 합니다. |



## Protected Methods

| Name  | Description                                                  |
| :---- | ------------------------------------------------------------ |
| Awake | 유니티 Awake입니다. 이 메소드를 사용하려면 `override` 를 하고, `base.Awake()` 를 남겨놓으세요. |



## Public Methods

| Name         | Description                           |
| :----------- | ------------------------------------- |
| Initialize   | 초기화 함수입니다.                    |
| OnInitialize | 초기화 될 때 실행될 함수입니다.       |
| OnStart      | 초기화가 다 끝나고 실행될 함수입니다. |



------

## Inherited Members

### Protected Static Properties

| Name                                                         | Description                                              |
| :----------------------------------------------------------- | -------------------------------------------------------- |
| [InstanceGroupTr](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity-PSP-System) | 인스턴스 매니저들이 부모로 삼는 최상위 Transform 입니다. |
| [ManagerLock](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity-PSP-ManagerLock) | 사용하지마세요                                           |



### Static Properties

| Name                                                         | Description                      |
| :----------------------------------------------------------- | -------------------------------- |
| [MainThread](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity-SP-MainThread) | 유니티 메인 스레드를 반환합니다. |
| [BackgroundThread](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity-SP-BackgroundThread) | 백그라운드 스레드를 반환합니다.  |



### Protected Static Methods

| Name                                                         | Description                                                  |
| :----------------------------------------------------------- | ------------------------------------------------------------ |
| [IsMainthread](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity-PSM-IsMainThread) | 이 메소드가 실행된 스레드가 유니티 메인스레드인지 반환합니다. |



### Public Methods

| Name                                                         | Description                                                  |
| :----------------------------------------------------------- | ------------------------------------------------------------ |
| [StartUnityUpdate](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity-PM-StartUnityUpdate) | 입력한 `iterator`를 유니티 메인 스레드에서 `iteration` 합니다. |
| [StartBackgroundUpdate](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity-PM-StartBackgroundUpdate) | 입력한 `iterator`를 백그라운드 스레드에서 `iteration` 합니다. |
| [StopUnityUpdate](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity-PM-StopUnityUpdate) | 입력한 [CoreRoutine](https://github.com/Syadeu/CoreSystem/wiki/CoreRoutine)을 정지합니다. |
| [StopBackgroundUpdate](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity-PM-StopBackgroundUpdate) | 입력한 [CoreRoutine](https://github.com/Syadeu/CoreSystem/wiki/CoreRoutine)을 정지합니다. |

