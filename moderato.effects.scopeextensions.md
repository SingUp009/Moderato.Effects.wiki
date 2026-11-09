# `ScopeExtensions`

Namespace: `Moderato.Effects`

Scope operations that accept a case of the scope's error union.

```csharp
public static class ScopeExtensions
```

## `Acquire`

```csharp
public static ValueTask<T> Acquire<T, E, ECase, R>(this Scope<E, R> scope, Resource<T, ECase, R> resource) where E : IUnionCase<E, ECase>
```

Acquires a resource whose error ∈ the scope's error union; an Err ends the block.

## `Get`

```csharp
public static T Get<T, E, ECase, R>(this Scope<E, R> scope, Result<T, ECase> result) where E : IUnionCase<E, ECase>
```

Returns the value of a result whose error ∈ the scope's error union; an Err ends the block.

## `Run`

```csharp
public static ValueTask<T> Run<T, E, ECase, R>(this Scope<E, R> scope, Effect<T, ECase, R> effect) where E : IUnionCase<E, ECase>
```

Runs an effect whose error ∈ the scope's error union; an Err ends the block.

