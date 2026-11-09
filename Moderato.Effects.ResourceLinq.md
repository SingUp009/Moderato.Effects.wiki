# `ResourceLinq`

Namespace: `Moderato.Effects`

LINQ query syntax for [`Resource<T, E, R>`](Moderato.Effects.Resource%5BT%2C%20E%2C%20R%5D), releasing in reverse order of acquisition.

```csharp
public static class ResourceLinq
```

## `Select`

```csharp
public static Resource<U, E, R> Select<T, E, R, U>(this Resource<T, E, R> source, Func<T, U> selector)
```

## `SelectMany`

```csharp
public static Resource<U, E, R> SelectMany<T, E, R, U>(this Resource<T, E, R> source, Func<T, Resource<U, E, R>> selector)
```

## `SelectMany`

```csharp
public static Resource<V, E, R> SelectMany<T, E, R, U, V>(this Resource<T, E, R> source, Func<T, Resource<U, E, R>> selector, Func<T, U, V> resultSelector)
```

## `SelectMany`

```csharp
public static Resource<V, E, R> SelectMany<T, E, R, U, V>(this Resource<T, E, R> source, Func<T, Resource<U, Never, R>> selector, Func<T, U, V> resultSelector)
```

## `SelectMany`

```csharp
public static Resource<V, E, R> SelectMany<T, E, R, U, V>(this Resource<T, Never, R> source, Func<T, Resource<U, E, R>> selector, Func<T, U, V> resultSelector)
```

## `SelectMany`

```csharp
public static Resource<V, Never, R> SelectMany<T, R, U, V>(this Resource<T, Never, R> source, Func<T, Resource<U, Never, R>> selector, Func<T, U, V> resultSelector)
```

