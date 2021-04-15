_Namespace: Syadeu.Database_

```csharp
[AttributeUsage(AttributeTargets.Struct)]
public sealed class SQLiteTableAttribute : Attribute
```

구조체를 [SQLiteDatabase](https://github.com/Syadeu/CoreSystem/wiki/SQLiteDatabase) 용 데이터 테이블로 선언합니다.

**Inheritance**: Attribute -> SQLiteTableAttribute  

## Overview

## Remarks

## Description

## Examples

```c#
// SQLite에서 사용하는 데이터 구조임을 선언합니다.
// 해당 어트리뷰트를 참조하지않으면 SQLiteDatabase 에서 읽어올 수 없고,
// CoreSystemException 을 Throw 합니다.
[SQLiteTable]
public struct TestTable
{
    // SQLite 테이블내, 값임을 선언합니다.
    // 이 어트리뷰트가 없으면 해당 변수는 Injection에서 무시됩니다.
    [SQLiteDatabase] public int Idx { get; set; }
    [SQLiteDatabase] public string TestValue { get; set; }
}
```





------

