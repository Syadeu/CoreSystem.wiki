_Namespace: Syadeu.Presentation.Attributes_
```csharp
public interface IAttributeOnProxyRemoved
```

이 어트리뷰트의 부모 [Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity) 의 프록시 오브젝트가 할당 해제되었을 때의 구현부입니다.

**Inheritance**: System.Object -> IAttributeOnProxyRemoved  
**Derived**: [IAttributeOnProxy](https://github.com/Syadeu/CoreSystem/wiki/IAttributeOnProxy)  

## Overview

* 프록시 오브젝트와 밀접한 관련을 [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 들만 해당 구현을 하도록 하여, 시스템 리소스를 최적화합니다.

## Remarks

## Description

## Examples

아래는 [AttributeProcessor\<T>](https://github.com/Syadeu/CoreSystem/wiki/AttributeProcessor%60T) 에 이 구현부를 사용하여 proxy 에 대한 컨트롤을 하는 방법에 대해 설명합니다.

```csharp
// proxy 는 ProxyTransform 이 있는 Entity 에게만 영향을 주므로,
// 해당 타입을 먼저 제한합니다.
[AttributeAcceptOnly(typeof(EntityBase))]
public class TestAttribute : AttributeBase
{
    
}
internal sealed class TestAttributeProcessor : AttributeProcessor<TestAttribute>, IAttributeOnProxyRemoved
{
    public void OnProxyRemoved(IAttribute attribute, Entity<IEntity> entity, RecycleableMonobehaviour monoObj)
    {
        // entity 에 proxy 가 제거되었을 때 실행되는 메소드입니다.
        // 만약 entity에 proxy 가 할당되어있는 상태에서
        // 파괴된다면 OnProxyRemoved 를 먼저 call하고,
        // entity 의 파괴절차가 실행됩니다.
        
        // 사용자가 타입을 지정하고 사용하므로, 여기서는 목표
        // Attribute 의 타입을 명시적으로 변환할 수 있습니다.
        TestAttribute att = (TestAttribute)attribute;
    }
}
```



------

