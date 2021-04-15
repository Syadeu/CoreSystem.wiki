_Namespace: Syadeu.FMOD_

```csharp
public class SoundGUID : IValidation
```

사운드의 고유 ID입니다.

**Inheritance**: System.[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0) -> SoundGUID  
**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation)

## Overview

* FMOD Event 를 런타임에서 불러오기 쉽게 만든 고유 식별 객체입니다.

## Remarks

## Description

## Examples



------

## Properties

| Name             | Description                                      |
| :--------------- | ------------------------------------------------ |
| EventPath        | FMOD 이벤트 경로입니다.                          |
| Index            | 이 사운드 고유 ID의 인덱스입니다.                |
| GUID             | 이 사운드 고유 ID의 식별자입니다.                |
| Preload          | 이 사운드 이벤트가 미리 로드되었는지 반환합니다. |
| EventDescription | 이 사운드 이벤트의 FMOD 정보를 반환합니다.       |
| Parameters       | 이 사운드 이벤트의 변수값들입니다.               |
| Initialized      | 이 사운드 고유 ID가 초기화되었는지 반환합니다.   |



## Public Methods

| Name            | Description                              |
| :-------------- | ---------------------------------------- |
| IsValid         | 이 사운드 고유 ID가 유효한지 반환합니다. |
| Initialize      | 이 사운드 고유 ID를 초기화합니다.        |
| TryGetParameter | 이 사운드 고유 ID내 변수값을 읽어옵니다. |

