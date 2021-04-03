_Namespace: Syadeu.Mono_
```csharp
public class GridManager : StaticManager<GridManager>
```

2D Plane 위에 그리드를 쉽게 데이터화하여 원하는 데이터를 넣거나 수정, 바이너리로 저장 및 불러올 수 있는 매니저 객체입니다.

**Inheritance**: [StaticManager\<T>](https://github.com/Syadeu/CoreSystem/wiki/StaticManager) -> GridManager  

## Overview
* 주어진 공간을 입력한 사이즈에 맞춰서 그리드를 데이터로 생성할 수 있습니다.
* 생성한 그리드를 바이너리로 저장하거나 불러올 수 있습니다.
* Unity NavMesh 와 연동하여, Obstacle이 존재하는 구간을 감지할 수 있습니다.
* `#define CORESYSTEM_UNSAFE`를 통해, 포인터로 대규모 그리드 탐색을 할 수 있습니다. 

## Remarks
GridManager는 쉽게 말해, 월드를 평면 좌표에 데이터만으로 재구성한 Grid를 만들어주고, 관리하는 매니저 객체입니다.  

Grid와 각 GridCell들은 사용자가 정의한 커스텀 데이터를 담을 수 있는 강력한 기능을 지원합니다. 단 해당 데이터는 반드시 `struct` 이어야되며, Serializable 어트리뷰트와 ITag 구현부를 상속하여야됩니다. 해당 데이터 내 managed 타입을 포함하지않으면 성능은 더더욱 개선됩니다.  

이러한 조건들은 이후 더 강력한 기능인 바이너리 캐스트와 메모리 캐스팅을 위함입니다. C#에서의 managed 타입은 메모리 사이즈를 측정할 수 없어 불가피하게 Serializable 어트리뷰트를 선언받아 MemoryStream으로 바이너리 변환을 시도합니다. 탐색은 사용자 선언부에 따라, 인덱스가 아닌 포인터 탐색으로 조금 더 빠른 접근도 지원합니다.  

Grid를 바이너리 형태로 변환하려면 반드시 BinaryWrapper 로 변환되어야하며, 다시 바이너리를 Grid를 가져올때도 바이너리에서  BinaryWrapper로 먼저 변환되어야합니다. 

## Description
![1](https://user-images.githubusercontent.com/59386372/111844604-b1e19880-8946-11eb-9e32-6a1211fcc5e5.PNG)
![2](https://user-images.githubusercontent.com/59386372/111844607-b312c580-8946-11eb-9dad-d9ae86a74ceb.PNG)
![3](https://user-images.githubusercontent.com/59386372/111844608-b312c580-8946-11eb-92bf-7584eaa9d5ee.PNG)
