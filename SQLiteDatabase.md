_Namespace: Syadeu.Database_
```csharp
public struct SQLiteDatabase : IValidation
```

[SQLiteTable](https://github.com/Syadeu/CoreSystem/wiki/SQLiteTable), 
[SQLiteColumn](https://github.com/Syadeu/CoreSystem/wiki/SQLiteColumn)의 데이터베이스의 최상위 구조체

**Inheritance**: [Object](https://docs.microsoft.com/ko-kr/dotnet/api/system.object?view=net-5.0) -> [SQLiteDatabase](https://github.com/Syadeu/CoreSystem/blob/main/Runtime/Database/SQLite/SQLiteDatabase.cs)  
**Implements**: [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation)

## Overview
* 편리하게 db 데이터를 제작할 수 있습니다.
* 원하는 형태로 데이터 테이블을 가공받아 사용할 수 있습니다.

## Remarks
데이터베이스를 불러올려면 [Initialize(string, string, bool)](https://github.com/Syadeu/CoreSystem/wiki/SQLiteDatabase-Initialize)으로 데이터베이스 구조체를 생성해야합니다.
[BackgroundJob](https://github.com/Syadeu/CoreSystem/wiki/BackgroundJob)을 반환하는 모든 작업은 호출된 순서에 의해 순차적으로 수행되며, 이 작업이 수행되는 동안 SearchTable(string, string, object)과 같이
데이터베이스에 직접 연결하여 불러오는 메소드들은 피해야됩니다. 이를 안전하게 사용하려면 IsConnectionOpened으로 먼저 체크 후 사용하세요.
   
LoadInMemory가 True일 경우, 모든 테이블들은 [SQLiteTable](https://github.com/Syadeu/CoreSystem/wiki/SQLiteTable)의 형태로 Tables에 저장되며, 이를 그대로 TryGetTable(in string, out SQLiteTable)으로 불러서 사용하거나,
SQLiteTableAttribute를 상속받은 구조체를 사용하여 TryGetTableValue\<T>(in string, int, out T), 혹은 SQLiteTable.TryReadLine\<T>(in int, out T)으로 가공된 데이터로 받아서 사용할 수 있습니다.
   
사용자 정의된 [SQLiteTableAttribute](https://github.com/Syadeu/CoreSystem/wiki/SQLiteTableAttribute) 구조체로 가공된 데이터를 받아오면
쉽고 간편하게 데이터 재가공 및 읽기가 가능하다는 장점이 있지만, 시스템 비용이 크다는 단점이 존재합니다.
매우 많은 작업(예를 들어 for, 혹은 foreach와 같은 iteration 작업들)은
데이터를 가공하여 사용하는 대신, SQLiteTable.TryReadLine(in int, out IReadOnlyList\<KeyValuePair\<string, object>>),
SQLiteTable.CompairLine\<TKey>(TKey, in [ISQLiteReadOnlyTable](https://github.com/Syadeu/CoreSystem/wiki/ISQLiteReadOnlyTable))과 같이 미가공 데이터를 사용하거나 반환하는 비용이 작은 메소드로 대체될 수 있습니다. 

## Description
아래는 엔진내에서 db 파일을 Profiling 할 수 있는 툴 입니다.
![1](https://user-images.githubusercontent.com/59386372/111844732-ebb29f00-8946-11eb-9d7a-dcd8b07dbfa7.PNG)

## Examples
새로운 db 구조를 생성하려면, 먼저 db를 구성할 테이블을 정의하여야합니다.  
아래는 헷갈리는 `string` 형식의 쿼리문으로 테이블을 구성하는 방법이 아닌, 보다 익숙한 형태로 테이블을 정의하는 방법에 대해 설명합니다.

```csharp
[SQLiteTable]
public struct SQLiteTestTableData
{
    [SQLiteDatabase(IsPrimaryKey = true)] public int Idx { get; set; }
    [SQLiteDatabase] public string TestString { get; set; }
    [SQLiteDatabase] public float TestSingle { get; set; }
    [SQLiteDatabase] public double TestDouble { get; set; }

    [SQLiteDatabase] public byte[] TestBinary { get; set; }

    [SQLiteDatabase] public UnityEngine.Vector3 TestVector3 { get; set; }
    [SQLiteDatabase] public Unity.Mathematics.float3 TestFloat3 { get; set; }
}
```