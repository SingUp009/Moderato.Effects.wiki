# `CommitNotConfirmed`

Namespace: `Moderato.Effects.EntityFrameworkCore`

A commit whose result could not be confirmed.

```csharp
public sealed record CommitNotConfirmed
```

Implements: `IEquatable<CommitNotConfirmed>`

## `CommitNotConfirmed`

```csharp
public CommitNotConfirmed(Exception cause)
```

## `Cause`

```csharp
public Exception Cause { get; }
```

## `Equals`

```csharp
public bool Equals(CommitNotConfirmed? other)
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
public static bool operator ==(CommitNotConfirmed? left, CommitNotConfirmed? right)
```

## `op_Inequality`

```csharp
public static bool operator !=(CommitNotConfirmed? left, CommitNotConfirmed? right)
```

