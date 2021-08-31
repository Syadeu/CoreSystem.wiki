_Namespace: Syadeu.Presentation_

```csharp
public interface IPresentationSystemGroup : IValidation
```

PresentationSystemGroup\<T> 의 구현부입니다. 직접 상속은 허용하지 않습니다.

**Inheritance**: System.Object -> IPresentationSystemGroup  
**Derived**: PresentationSystemGroup\<T>  
**Implements**: IValidation  

## Overview

* Presentation 시스템 외부, 혹은 다양한 접근 경로를 제공하기 위해 설계되었습니다.

## Remarks

## Description

## Examples



------

## Properties

| Name    | Description                                                  |
| ------- | ------------------------------------------------------------ |
| Systems | 이 그룹내에서 실행되고 있는 모든 PresentationSystem\<T> 배열을 반환합니다. |



## Methods

| Name    | Description                                                 |
| ------- | ----------------------------------------------------------- |
| Start() | 이 그룹내 모든 시스템(PresentationSystem\<T>)를 실행합니다. |
| Stop()  | 이 그룹내 모든 시스템(PresentationSystem\<T>)를 정지합니다. |

