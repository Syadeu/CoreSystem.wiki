_Namespace: Syadeu.Database_
```csharp
internal interface IRecycleable
```

**Inheritance**: [Object](https://docs.microsoft.com/ko-kr/dotnet/api/system.object?view=net-5.0) -> IRecycleable  

## Overview

## Remarks

## Description

------

## Properties

| Name      | Description |
| :-------- | ----------- |
| transform |             |



## Methods

| Name         | Description                                                  |
| :----------- | ------------------------------------------------------------ |
| OnInitialize | 이 오브젝트가 재사용 풀에서 대기 중, 요청에 의해 다시 꺼내져왔을때 호출되는 함수입니다. |
| OnTerminate  | 이 오브젝트가 사용을 마치고, 재사용 풀로 되돌아 갈때 호출되는 함수입니다. |
| Terminate    | 이 오브젝트의 사용이 완료되었음을 알리는 함수입니다.         |

