_Namespace: Syadeu.Presentation_  
_File: [ProcessorBase.cs](https://github.com/Syadeu/CoreSystem/blob/develop/Runtime/Presentation/EntitySystem/ProcessorBase.cs)_

```csharp
[RequireDerived]
public abstract class ProcessorBase
```

[EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase), [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase) 혹은 [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase) 를 상속받는 모든 오브젝트들의 구현부를 작성할 수 있는 프로세서의 가장 기초 `abstract class` 입니다. [EntityDataProcessor](https://github.com/Syadeu/CoreSystem/wiki/EntityDataProcessor), [AttributeProcessor](https://github.com/Syadeu/CoreSystem/wiki/AttributeProcessor) 를 통해 해당 오브젝트의 구현이 어떻게 이루어질 것인가에 대해 정의할 수 있습니다.

**Inheritance**: System.Object -> ProcessorBase  
**Derived**: [IEntityDataProcessor](https://github.com/Syadeu/CoreSystem/wiki/IEntityDataProcessor), [IAttributeProcessor](https://github.com/Syadeu/CoreSystem/wiki/IAttributeProcessor)  

## Overview

* 모든 프로세서들의 기본 `abstract` 입니다.

## Remarks

이 클래스의 직접 상속은 허용하지 않습니다. 상위 클래스 ([EntityDataProcessor](https://github.com/Syadeu/CoreSystem/wiki/EntityDataProcessor), [AttributeProcessor](https://github.com/Syadeu/CoreSystem/wiki/AttributeProcessor)) 를 상속하세요.

## Description

## Examples



------

