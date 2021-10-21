_Namespace: Syadeu.Presentation.Components_  
_File: [INotifyComponent.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/Components/INotifyComponent.cs)_

```csharp
public interface INotifyComponent<TComponent> : INotifyComponent where TComponent : unmanaged, IEntityComponent
```

이 [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase) 에 종속된 Syadeu.Collections.IEntityComponent 를 선언합니다. 선언된 컴포넌트는 해당 오브젝트 파괴시 자동으로 제거됩니다. 만약 [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable?view=net-5.0) 을 컴포넌트가 상속받고 있다면 자동으로 수행합니다.

**Inheritance**: System.[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0) -> INotifyComponent\<TComponent>  
**Derived**: asdasd  
**Implements**: INotifyComponent  

## Overview

* 1

## Remarks

사용자가 유동적으로 컴포넌트를 추가 및 제거하고 싶다면 이 구현부를 상속받아서는 안됩니다. 이 구현부로 선언된 컴포넌트는 사용자에 의해 제거되서는 안됩니다.

## Description

## Examples



------

