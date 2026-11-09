# `RetryContext<E>`

Namespace: `Moderato.Effects`

What a retry policy sees after a failed attempt.

**`Attempt`:** How many attempts have run so far, counting the one that just failed.

```csharp
public readonly struct RetryContext<E>
```

Implements: `IEquatable<RetryContext<E>>`

## `RetryContext`

```csharp
public RetryContext()
```

## `RetryContext`

```csharp
public RetryContext(int Attempt, E Error)
```

What a retry policy sees after a failed attempt.

**`Attempt`:** How many attempts have run so far, counting the one that just failed.

## `Attempt`

```csharp
public int Attempt { get; init; }
```

How many attempts have run so far, counting the one that just failed.

## `Deconstruct`

```csharp
public void Deconstruct(out int Attempt, out E Error)
```

## `Equals`

```csharp
public bool Equals(RetryContext<E> other)
```

## `Equals`

```csharp
public override bool Equals(object obj)
```

## `Error`

```csharp
public E Error { get; init; }
```

## `Gen`

```csharp
public Effect<bool, Never, R> Gen<R>(Func<Scope<Never, R>, ValueTask<bool>> body)
```

Writes the policy as a Gen block, which cannot fail (`Scope<Never, R>`).

**`body`:** Returns whether to try again, after waiting as long as it likes.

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
public static bool operator ==(RetryContext<E> left, RetryContext<E> right)
```

## `op_Inequality`

```csharp
public static bool operator !=(RetryContext<E> left, RetryContext<E> right)
```

