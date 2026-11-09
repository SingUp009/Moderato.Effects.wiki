# `TimeoutError`

Namespace: `Moderato.Effects`

The error of an effect that did not finish in time.

```csharp
public sealed record TimeoutError
```

Implements: `IEquatable<TimeoutError>`

## `TimeoutError`

```csharp
public TimeoutError(TimeSpan After)
```

The error of an effect that did not finish in time.

## `After`

```csharp
public TimeSpan After { get; init; }
```

## `Deconstruct`

```csharp
public void Deconstruct(out TimeSpan After)
```

## `Equals`

```csharp
public bool Equals(TimeoutError? other)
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
public static bool operator ==(TimeoutError? left, TimeoutError? right)
```

## `op_Inequality`

```csharp
public static bool operator !=(TimeoutError? left, TimeoutError? right)
```

