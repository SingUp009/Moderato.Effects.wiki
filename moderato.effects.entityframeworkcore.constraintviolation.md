# `ConstraintViolation`

Namespace: `Moderato.Effects.EntityFrameworkCore`

A constraint rejected by the database.

```csharp
public sealed record ConstraintViolation
```

Implements: `IEquatable<ConstraintViolation>`

## `ConstraintViolation`

```csharp
public ConstraintViolation(ConstraintKind kind, Exception cause)
```

## `Cause`

```csharp
public Exception Cause { get; }
```

## `Equals`

```csharp
public bool Equals(ConstraintViolation? other)
```

## `Equals`

```csharp
public override bool Equals(object? obj)
```

## `GetHashCode`

```csharp
public override int GetHashCode()
```

## `Kind`

```csharp
public ConstraintKind Kind { get; }
```

## `ToString`

```csharp
public override string ToString()
```

## `op_Equality`

```csharp
public static bool operator ==(ConstraintViolation? left, ConstraintViolation? right)
```

## `op_Inequality`

```csharp
public static bool operator !=(ConstraintViolation? left, ConstraintViolation? right)
```

