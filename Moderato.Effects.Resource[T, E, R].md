# `Resource<T, E, R>`

Namespace: `Moderato.Effects`

A lazy description of a value released after use, through [`Effect<U, E, R> Resource<T, E, R>.Use<U>(Func<T, Effect<U, E, R>> use)`](Moderato.Effects.Resource%5BT%2C%20E%2C%20R%5D) or [`ValueTask<T> Scope<E, R>.Acquire<T>(Resource<T, E, R> resource)`](Moderato.Effects.Scope%5BE%2C%20R%5D); `default` is invalid.

```csharp
public readonly struct Resource<T, E, R>
```

## `Resource`

```csharp
public Resource()
```

## `AndThen`

```csharp
public Resource<U, E, R> AndThen<U>(Func<T, Resource<U, E, R>> binder)
```

Acquires a dependent second resource; release order is reversed.

## `Map`

```csharp
public Resource<U, E, R> Map<U>(Func<T, U> mapper)
```

Transforms the value; the release still gets the original.

## `MapErr`

```csharp
public Resource<T, F, R> MapErr<F>(Func<E, F> mapper)
```

## `Use`

```csharp
public Effect<U, E, R> Use<U>(Func<T, Effect<U, E, R>> use)
```

Acquires the value, runs `use` with it, then releases it however the use ended.

**`use`:** Builds the work using the value, which must not escape it.

## `Widen`

```csharp
public Resource<T, F, R> Widen<F>() where F : IUnionCase<F, E>
```

Widens the acquisition error to a union that has it as a case.

## `op_Implicit`

```csharp
public static implicit operator Resource<T, E, R>(Resource<T, Never, R> resource)
```

A resource that cannot fail to acquire can stand in for one with any error type.

