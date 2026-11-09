# `Suppressed`

Namespace: `Moderato.Effects`

A failure that was not chosen as the outcome.

**`Case`:** How it failed, never [`Succeeded`](Moderato.Effects.Succeeded).

**`Relation`:** How it relates to the outcome that was kept.

```csharp
public sealed record Suppressed
```

Implements: `IEquatable<Suppressed>`

## `Suppressed`

```csharp
public Suppressed(ExitCase Case, Relation Relation)
```

A failure that was not chosen as the outcome.

**`Case`:** How it failed, never [`Succeeded`](Moderato.Effects.Succeeded).

**`Relation`:** How it relates to the outcome that was kept.

## `Case`

```csharp
public ExitCase Case { get; init; }
```

How it failed, never [`Succeeded`](Moderato.Effects.Succeeded).

## `Deconstruct`

```csharp
public void Deconstruct(out ExitCase Case, out Relation Relation)
```

## `Equals`

```csharp
public bool Equals(Suppressed? other)
```

## `Equals`

```csharp
public override bool Equals(object? obj)
```

## `GetHashCode`

```csharp
public override int GetHashCode()
```

## `Relation`

```csharp
public Relation Relation { get; init; }
```

How it relates to the outcome that was kept.

## `ToString`

```csharp
public override string ToString()
```

## `op_Equality`

```csharp
public static bool operator ==(Suppressed? left, Suppressed? right)
```

## `op_Inequality`

```csharp
public static bool operator !=(Suppressed? left, Suppressed? right)
```

