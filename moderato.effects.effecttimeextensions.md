# `EffectTimeExtensions`

Namespace: `Moderato.Effects`

Cooperative time limits: the effect is canceled and awaited, releases included.

```csharp
public static class EffectTimeExtensions
```

## `Timeout`

```csharp
public static Effect<T, E, R> Timeout<T, E, R>(this Effect<T, E, R> effect, TimeSpan after) where E : IUnionCase<E, TimeoutError> where R : IHas<TimeProvider>
```

Fails with [`TimeoutError`](moderato.effects.timeouterror), a case of the error union, if the effect runs out of time.

**`after`:** The time limit, at most about 49.7 days; zero expires without starting the effect, and `TimeSpan Timeout.InfiniteTimeSpan` disables the limit.

## `Timeout`

```csharp
public static Effect<T, E, R> Timeout<T, E, R>(this Effect<T, E, R> effect, TimeSpan after, Func<TimeoutError, E> onTimeout) where R : IHas<TimeProvider>
```

Fails with the error `onTimeout` builds if the effect does not finish in time.

**`after`:** The time limit, at most about 49.7 days; zero expires without starting the effect, and `TimeSpan Timeout.InfiniteTimeSpan` disables the limit.

## `Timeout`

```csharp
public static Effect<T, TimeoutError, R> Timeout<T, R>(this Effect<T, Never, R> effect, TimeSpan after) where R : IHas<TimeProvider>
```

Fails with [`TimeoutError`](moderato.effects.timeouterror) if the effect does not finish in time.

**`after`:** The time limit, at most about 49.7 days; zero expires without starting the effect, and `TimeSpan Timeout.InfiniteTimeSpan` disables the limit.

## `Timeout`

```csharp
public static Effect<T, TimeoutError, R> Timeout<T, R>(this Effect<T, TimeoutError, R> effect, TimeSpan after) where R : IHas<TimeProvider>
```

Fails with [`TimeoutError`](moderato.effects.timeouterror) if the effect does not finish in time.

**`after`:** The time limit, at most about 49.7 days; zero expires without starting the effect, and `TimeSpan Timeout.InfiniteTimeSpan` disables the limit.

## `TimeoutResult`

```csharp
public static Effect<Result<T, TimeoutError>, E, R> TimeoutResult<T, E, R>(this Effect<T, E, R> effect, TimeSpan after) where R : IHas<TimeProvider>
```

Succeeds with `Err(TimeoutError)` if the effect runs out of time, making the timeout a value.

**`after`:** The time limit, at most about 49.7 days; zero expires without starting the effect, and `TimeSpan Timeout.InfiniteTimeSpan` disables the limit.

