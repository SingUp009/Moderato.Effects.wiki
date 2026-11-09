# `Exit<T, E>`

Namespace: `Moderato.Effects`

How a run ended: `Ok<T>`, `Err<E>`, [`Die`](Moderato.Effects.Die) or [`Interrupted`](Moderato.Effects.Interrupted). `default` is invalid.

```csharp
public readonly struct Exit<T, E>
```

Implements: `IUnion`, `IEquatable<Exit<T, E>>`

## `Exit`

```csharp
public Exit()
```

## `Exit`

```csharp
public Exit(Die die)
```

## `Exit`

```csharp
public Exit(Err<E> err)
```

## `Exit`

```csharp
public Exit(Interrupted interrupted)
```

## `Exit`

```csharp
public Exit(Ok<T> ok)
```

## `Equals`

```csharp
public bool Equals(Exit<T, E> other)
```

## `Equals`

```csharp
public override bool Equals(object? obj)
```

## `GetHashCode`

```csharp
public override int GetHashCode()
```

## `HasValue`

```csharp
public bool HasValue { get; }
```

False only for `default`.

## `ToString`

```csharp
public override string ToString()
```

## `TryGetValue`

```csharp
public bool TryGetValue(out Die? die)
```

## `TryGetValue`

```csharp
public bool TryGetValue(out Err<E> err)
```

Non-boxing access to the Err case.

## `TryGetValue`

```csharp
public bool TryGetValue(out Interrupted? interrupted)
```

## `TryGetValue`

```csharp
public bool TryGetValue(out Ok<T> ok)
```

Non-boxing access to the Ok case.

## `Value`

```csharp
public object? Value { get; }
```

The boxed case, or `null` for `default`; it allocates.

## `op_Equality`

```csharp
public static bool operator ==(Exit<T, E> left, Exit<T, E> right)
```

## `op_Inequality`

```csharp
public static bool operator !=(Exit<T, E> left, Exit<T, E> right)
```

