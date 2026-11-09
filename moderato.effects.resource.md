# `Resource`

Namespace: `Moderato.Effects`

Creates resources.

```csharp
public static class Resource
```

## `Make`

```csharp
public static Resource<T, E, R> Make<T, E, R>(Effect<T, E, R> acquire, Func<T, ExitCase, Effect<Unit, Never, R>> release)
```

A resource acquired by `acquire` and released by `release`.

**`release`:** Releases the value, given how the use ended, with an uncanceled token.

