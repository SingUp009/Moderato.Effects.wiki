# `OptimisticConcurrencyConflict`

Namespace: `Moderato.Effects.EntityFrameworkCore`

An EF save rejected by optimistic concurrency checks.

```csharp
public sealed record OptimisticConcurrencyConflict
```

Implements: `IEquatable<OptimisticConcurrencyConflict>`

## `OptimisticConcurrencyConflict`

```csharp
public OptimisticConcurrencyConflict(Exception cause)
```

## `Cause`

```csharp
public Exception Cause { get; }
```

## `Equals`

```csharp
public bool Equals(OptimisticConcurrencyConflict? other)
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
public static bool operator ==(OptimisticConcurrencyConflict? left, OptimisticConcurrencyConflict? right)
```

## `op_Inequality`

```csharp
public static bool operator !=(OptimisticConcurrencyConflict? left, OptimisticConcurrencyConflict? right)
```

