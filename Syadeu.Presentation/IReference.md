_Namespace: Syadeu.Presentation_

```csharp
[JsonConverter(typeof(ReferenceJsonConverter)), RequireImplementors]
public interface IReference : IValidation, IEquatable<IReference>
```

**Derived**: IReference\<T>, Reference, Reference\<T>  
**Implements**: IValidation, IEquatable\<IReference>

## Overview

* .

## Remarks

## Description

## Examples



------

_Namespace: Syadeu.Presentation_

```csharp
public interface IReference<T> : IReference, IEquatable<IReference<T>> where T : ObjectBase
```

**Derived**: Reference\<T>  
**Implements**: IReference, IEquatable<IReference\<T>>

## Overview

* .

## Remarks

## Description

## Examples



------

