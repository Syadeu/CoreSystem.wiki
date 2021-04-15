_Namespace: Syadeu.Database_

```csharp
public abstract class RecycleableDatabase<T> : IRecycleable, IDisposable, IValidation where T : class
```

재사용 가능 데이터 객체입니다.

**Inheritance**: System.[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0) -> RecycleableDatabase  
**Derived**: [FMODSound](https://github.com/Syadeu/CoreSystem/wiki/FMODSound)  
**Implements**: [IRecycleable](https://github.com/Syadeu/CoreSystem/wiki/IRecycleable), [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable?view=net-5.0), [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation)

## Overview

* 데이터 기반 객체를 쉽게 풀링할 수 있습니다.

## Remarks

## Description

## Examples

아래는 간단하게 데이터 객체를 정의하고, 해당 객체를 풀링하는 방법에 대해 설명합니다.

```c#
// 객체를 정의할때, 이 객체는 여러 코드에서 재사용이 될 객체가 됨으로,
// 생성자를 통해 초기값을 정의하는 것이 아닌,
// override OnInitialize를 통해 초기값을 정의하여야 합니다.
public sealed class TestClass : RecycleableDatabase<TestClass>
{
    /*
    	... Some Datas ...
    */
    protected override void OnInitialize()
    {
        /*
        	... Some Initialize Codes ...
        */
    }
}

public void TestPullingData()
{
    Debug.Log($"Instance Count: {TestClass.InstanceCount}");
    
    // 풀링할 인스턴스가 남아있으면 받아옵니다.
    // 이 예제에서는 이전에 아무 인스턴스도 만들지 않았으므로 null 를 반환합니다.
    TestClass _ins = TestClass.GetDatabase();
    if (_ins == null)
    {
        // new 키워드로 객체를 생성하면 자동으로 해당 객체의
        // 풀링 시스템에 편입됩니다.
        // 편입된 직후 객체는 Initialize를 호출합니다.
        _ins = new TestClass();
    }
    
    Debug.Log($"Instance Count: {TestClass.InstanceCount}");
    
    // 사용이 끝나면, 끝났음을 알리고 재사용 풀로 돌려보냅니다.
    _ins.Terminate();
}
```



------

## Public Static Properties

| Name          | Description |
| :------------ | ----------- |
| InstanceCount |             |
| Instances     |             |



## Properties

| Name                         | Description |
| :--------------------------- | ----------- |
| DataIndex                    |             |
| Activated                    |             |
| Disposed                     |             |
| `Deprecated` transform       |             |
| `Deprecated` WaitForDeletion |             |



## Public Static Methods

| Name        | Description |
| :---------- | ----------- |
| GetInstance |             |
| GetDatabase |             |



## Protected Static Methods

| Name         | Description |
| :----------- | ----------- |
| IsMainThread |             |



## Protected Methods

| Name         | Description |
| :----------- | ----------- |
| OnInitialize |             |
| OnTerminate  |             |



## Public Methods

| Name       | Description |
| :--------- | ----------- |
| Initialize |             |
| Terminate  |             |
| Dispose    |             |
| IsValid    |             |

