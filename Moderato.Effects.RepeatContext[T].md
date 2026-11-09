# `RepeatContext<T>`

Namespace: `Moderato.Effects`

What a repeat policy sees after a successful run.

**`Repetition`:** How many times the effect has run so far.

```csharp
public readonly struct RepeatContext<T>
```

Implements: `IEquatable<RepeatContext<T>>`

## `RepeatContext`

```csharp
public RepeatContext()
```

## `RepeatContext`

```csharp
public RepeatContext(int Repetition, T Value)
```

What a repeat policy sees after a successful run.

**`Repetition`:** How many times the effect has run so far.

## `Deconstruct`

```csharp
public void Deconstruct(out int Repetition, out T Value)
```

## `Equals`

```csharp
public bool Equals(RepeatContext<T> other)
```

## `Equals`

```csharp
public override bool Equals(object obj)
```

## `Gen`

```csharp
public Effect<bool, Never, R> Gen<R>(Func<Scope<Never, R>, ValueTask<bool>> body)
```

Writes the policy as a Gen block, which cannot fail (`Scope<Never, R>`).

**`body`:** Returns whether to run again, after waiting as long as it likes.

## `GetHashCode`

```csharp
public override int GetHashCode()
```

## `Repetition`

```csharp
public int Repetition { get; init; }
```

How many times the effect has run so far.

## `ToString`

```csharp
public override string ToString()
```

## `Value`

```csharp
public T Value { get; init; }
```

## `op_Equality`

```csharp
public static bool operator ==(RepeatContext<T> left, RepeatContext<T> right)
```

## `op_Inequality`

```csharp
public static bool operator !=(RepeatContext<T> left, RepeatContext<T> right)
```

