_Namespace: Syadeu.Presentation.Attributes_
```csharp
[Preserve]
public abstract class AttributeProcessor : ProcessorBase, IAttributeProcessor
```

[AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 의 동작부를 선언할 수 있습니다.

**Inheritance**: [ProcessorBase](https://github.com/Syadeu/CoreSystem/wiki/ProcessorBase) -> AttributeProcessor  
**Derived**: asdasd  
**Implements**: [IAttributeProcessor](https://github.com/Syadeu/CoreSystem/wiki/IAttributeProcessor)  

## Overview

* [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 의 각 행동별 동작에 대해 구현할 수 있습니다.
* 동작이 없는 [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 의 메소드 호출을 피하기 위해 구현과 동작이 분리되었습니다. C++ header 와 cpp 와 유사한 구조를 가집니다.

## Remarks

이 `abstract` 를 상속받는 객체는 추가 동작을 구현할 수 있습니다.  [IAttributeOnProxy](https://github.com/Syadeu/CoreSystem/wiki/IAttributeOnProxy), [IAttributeOnProxyCreated](https://github.com/Syadeu/CoreSystem/wiki/IAttributeOnProxyCreated), [IAttributeOnProxyRemoved](https://github.com/Syadeu/CoreSystem/wiki/IAttributeOnProxyRemoved) 를 참조하세요.

목표 [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 의 타입을 지정하여 동작을 구현할 수 있습니다. [AttributeProcessor\<T>](https://github.com/Syadeu/CoreSystem/wiki/AttributeProcessor%60T) 를 참조하세요.

## Description

## Examples



------

