# `Concurrency`

Namespace: `Moderato.Effects`

How a group of effects runs; `default` = [`Concurrency Concurrency.Sequential`](Moderato.Effects.Concurrency).

```csharp
public readonly struct Concurrency
```

Implements: `IEquatable<Concurrency>`

## `Concurrency`

```csharp
public Concurrency()
```

## `Equals`

```csharp
public bool Equals(Concurrency other)
```

## `Equals`

```csharp
public override bool Equals(object? obj)
```

## `GetHashCode`

```csharp
public override int GetHashCode()
```

## `IsParallel`

```csharp
public bool IsParallel { get; }
```

Whether the effects run at the same time.

## `MaxDegree`

```csharp
public int? MaxDegree { get; }
```

The most effects running at once; `null` = unbounded or sequential.

## `Parallel`

```csharp
public static Concurrency Parallel { get; }
```

All at once, each started on the thread pool.

## `Sequential`

```csharp
public static Concurrency Sequential { get; }
```

One at a time, in order, on the caller's flow, so non-thread-safe services are safe.

## `ToString`

```csharp
public override string ToString()
```

## `WithMaxDegree`

```csharp
public Concurrency WithMaxDegree(int maxDegree)
```

Parallel, with at most `maxDegree` effects running at the same time.

**`maxDegree`:** The limit, ≥ 1.

## `op_Equality`

```csharp
public static bool operator ==(Concurrency left, Concurrency right)
```

## `op_Inequality`

```csharp
public static bool operator !=(Concurrency left, Concurrency right)
```

