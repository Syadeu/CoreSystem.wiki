_Namespace: Syadeu.Presentation.Entities_
```csharp
[Preserve]
public abstract class EntityDataProcessor : ProcessorBase, IEntityDataProcessor
```

[EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 의 동작부를 선언할 수 있습니다.

**Inheritance**: [ProcessorBase](https://github.com/Syadeu/CoreSystem/wiki/ProcessorBase) -> EntityDataProcessor  
**Derived**: asdasd  
**Implements**: [IEntityDataProcessor](https://github.com/Syadeu/CoreSystem/wiki/IEntityDataProcessor)  

## Overview

* [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 의 각 행동별 동작에 대해 구현할 수 있습니다.
* 동작이 없는 [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 의 메소드 호출을 피하기 위해 구현과 동작이 분리되었습니다. C++ header 와 cpp 와 유사한 구조를 가집니다.

## Remarks

목표 [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase) 의 타입을 지정하여 동작부를 선언할 수 있습니다. [EntityDataProcessor\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityDataProcessor%60T) 를 참조하세요.

## Description

## Examples



------

