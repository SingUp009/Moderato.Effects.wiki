# `EnvironmentRunExtensions`

Namespace: `Moderato.Effects`

Runs effects whose environment the library provides.

```csharp
public static class EnvironmentRunExtensions
```

## `RunAsync`

```csharp
public static ValueTask<Result<T, E>> RunAsync<T, E>(this Effect<T, E, DefaultEnvironment> effect, CancellationToken cancellationToken = default(CancellationToken))
```

## `RunAsync`

```csharp
public static ValueTask<Result<T, E>> RunAsync<T, E>(this Effect<T, E, DefaultEnvironment> effect, CancellationToken cancellationToken, EffectRunOptions options)
```

## `RunAsync`

```csharp
public static ValueTask<Result<T, E>> RunAsync<T, E>(this Effect<T, E, EmptyEnvironment> effect, CancellationToken cancellationToken = default(CancellationToken))
```

## `RunAsync`

```csharp
public static ValueTask<Result<T, E>> RunAsync<T, E>(this Effect<T, E, EmptyEnvironment> effect, CancellationToken cancellationToken, EffectRunOptions options)
```

## `RunExitAsync`

```csharp
public static ValueTask<Exit<T, E>> RunExitAsync<T, E>(this Effect<T, E, DefaultEnvironment> effect, CancellationToken cancellationToken = default(CancellationToken))
```

## `RunExitAsync`

```csharp
public static ValueTask<Exit<T, E>> RunExitAsync<T, E>(this Effect<T, E, DefaultEnvironment> effect, CancellationToken cancellationToken, EffectRunOptions options)
```

## `RunExitAsync`

```csharp
public static ValueTask<Exit<T, E>> RunExitAsync<T, E>(this Effect<T, E, EmptyEnvironment> effect, CancellationToken cancellationToken = default(CancellationToken))
```

## `RunExitAsync`

```csharp
public static ValueTask<Exit<T, E>> RunExitAsync<T, E>(this Effect<T, E, EmptyEnvironment> effect, CancellationToken cancellationToken, EffectRunOptions options)
```

