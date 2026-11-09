# `UnclassifiedDatabaseFailure`

Namespace: `Moderato.Effects.EntityFrameworkCore`

A database failure without a more specific standard case.

```csharp
public sealed record UnclassifiedDatabaseFailure
```

Implements: `IEquatable<UnclassifiedDatabaseFailure>`

## `UnclassifiedDatabaseFailure`

```csharp
public UnclassifiedDatabaseFailure(Exception cause)
```

## `Cause`

```csharp
public Exception Cause { get; }
```

## `Equals`

```csharp
public bool Equals(UnclassifiedDatabaseFailure? other)
```

## `Equals`

```csharp
public override bool Equals(object? obj)
```

## `GetHashCode`

```csharp
public override int GetHashCode()
```

## `ToString`

```csharp
public override string ToString()
```

## `op_Equality`

```csharp
public static bool operator ==(UnclassifiedDatabaseFailure? left, UnclassifiedDatabaseFailure? right)
```

## `op_Inequality`

```csharp
public static bool operator !=(UnclassifiedDatabaseFailure? left, UnclassifiedDatabaseFailure? right)
```

