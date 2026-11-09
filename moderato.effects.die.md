# `Die`

Namespace: `Moderato.Effects`

The run ended because a defect (an unexpected exception) escaped.

**`Suppressed`:** Failures alongside the defect that were not chosen as the outcome.

```csharp
public sealed record Die
```

Implements: `IEquatable<Die>`

## `Die`

```csharp
public Die(Exception Exception, IReadOnlyList<Suppressed> Suppressed)
```

The run ended because a defect (an unexpected exception) escaped.

**`Suppressed`:** Failures alongside the defect that were not chosen as the outcome.

## `Deconstruct`

```csharp
public void Deconstruct(out Exception Exception, out IReadOnlyList<Suppressed> Suppressed)
```

## `Deconstruct`

```csharp
public void Deconstruct(out Exception exception)
```

Enables `Die(var exception)` patterns.

## `Equals`

```csharp
public bool Equals(Die? other)
```

## `Equals`

```csharp
public override bool Equals(object? obj)
```

## `Exception`

```csharp
public Exception Exception { get; init; }
```

## `GetHashCode`

```csharp
public override int GetHashCode()
```

## `OmittedSuppressed`

```csharp
public int OmittedSuppressed { get; init; }
```

How many suppressed failures were left out for being too many.

## `Suppressed`

```csharp
public IReadOnlyList<Suppressed> Suppressed { get; init; }
```

Failures alongside the defect that were not chosen as the outcome.

## `ToString`

```csharp
public override string ToString()
```

## `op_Equality`

```csharp
public static bool operator ==(Die? left, Die? right)
```

## `op_Inequality`

```csharp
public static bool operator !=(Die? left, Die? right)
```

