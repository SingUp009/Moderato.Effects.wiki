# `EffectUnionExtensions`

Namespace: `Moderato.Effects`

Operations that need the error to be a union with a given case.

```csharp
public static class EffectUnionExtensions
```

## `CatchCase`

```csharp
public static Effect<T, E, R> CatchCase<T, E, R, TCase>(this Effect<T, E, R> effect, Func<TCase, Effect<T, E, R>> handler) where E : IUnionCase<E, TCase>
```

Recovers from one case of the error union, as in `(NotFound nf) => ...`.

## `CatchCase`

```csharp
public static Effect<T, E, R> CatchCase<T, E, R, TCase>(this Effect<T, E, R> effect, Func<TCase, Effect<T, Never, R>> handler) where E : IUnionCase<E, TCase>
```

Recovers from one case of the error union with an effect that cannot fail.

