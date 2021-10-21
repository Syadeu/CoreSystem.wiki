_Namespace: Syadeu.Collections_
```csharp
public interface IEntityComponent
```

[EntityData\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityData), [Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity) 에 추가될 수 있는 컴포넌트를 만듭니다.

**Inheritance**: System.Object -> IEntityComponent  
**Derived**: asdasd  

## Overview

* 1

## Remarks

사용자는 추가로 IDisposable 을 상속하여 엔티티가 파괴될 때 실행할 메모리 수집을 선언할 수 있습니다. INotifyComponent\<T> 를 참조하세요.

선언된 컴포넌트는 EntityData\<T>.AddComponent\<TComponent>(TComponent), Entity\<T>.AddComponent\<TComponent>(TComponent) 로 추가할 수 있고, EntityData\<T>.GetComponent\<TComponent>(), Entity\<T>.GetComponent\<TComponent>() 를 통해 가져올 수 있습니다.

## Description

## Examples



------

