# `EffectLinq`

Namespace: `Moderato.Effects`

LINQ query syntax for [`Effect<T, E, R>`](Moderato.Effects.Effect%5BT%2C%20E%2C%20R%5D), short-circuiting on the first failure; a step that cannot fail mixes with any error type.

```csharp
public static class EffectLinq
```

## `Select`

```csharp
public static Effect<U, E, R> Select<T, E, R, U>(this Effect<T, E, R> source, Func<T, U> selector)
```

## `SelectMany`

```csharp
public static Effect<U, E, R> SelectMany<T, E, R, U>(this Effect<T, E, R> source, Func<T, Effect<U, E, R>> selector)
```

## `SelectMany`

```csharp
public static Effect<V, E, R> SelectMany<T, E, R, U, V>(this Effect<T, E, R> source, Func<T, Effect<U, E, R>> selector, Func<T, U, V> resultSelector)
```

## `SelectMany`

```csharp
public static Effect<V, E, R> SelectMany<T, E, R, U, V>(this Effect<T, E, R> source, Func<T, Effect<U, Never, R>> selector, Func<T, U, V> resultSelector)
```

## `SelectMany`

```csharp
public static Effect<V, E, R> SelectMany<T, E, R, U, V>(this Effect<T, Never, R> source, Func<T, Effect<U, E, R>> selector, Func<T, U, V> resultSelector)
```

## `SelectMany`

```csharp
public static Effect<V, Never, R> SelectMany<T, R, U, V>(this Effect<T, Never, R> source, Func<T, Effect<U, Never, R>> selector, Func<T, U, V> resultSelector)
```

