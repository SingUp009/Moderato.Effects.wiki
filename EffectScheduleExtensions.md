# `EffectScheduleExtensions`

Namespace: `Moderato.Effects`

Retry on Err and Repeat on Ok, rerunning the effect from the start; defects and interruptions are never retried.

```csharp
public static class EffectScheduleExtensions
```

## `Repeat`

```csharp
public static Effect<T, E, R> Repeat<T, E, R, TNeed>(this Effect<T, E, R> effect, Schedule<TNeed> schedule, Func<T, bool>? when = null) where R : IHas<TimeProvider>, TNeed
```

Runs again on Ok as the schedule says, with what it needs from the environment.

**`when`:** Which values to run again after; all by default.

## `Repeat`

```csharp
public static Effect<T, E, R> Repeat<T, E, R>(this Effect<T, E, R> effect, Func<RepeatContext<T>, Effect<bool, Never, R>> policy)
```

Runs again on Ok while the policy, which does its own waiting, returns `true`.

**`policy`:** Decides, after each successful run, whether to run again.

## `Repeat`

```csharp
public static Effect<T, E, R> Repeat<T, E, R>(this Effect<T, E, R> effect, Schedule schedule, Func<T, bool>? when = null) where R : IHas<TimeProvider>
```

Runs again on Ok as the schedule says, ending with the last value or the first Err.

**`when`:** Which values to run again after; all by default.

## `Retry`

```csharp
public static Effect<T, E, R> Retry<T, E, R, TNeed>(this Effect<T, E, R> effect, Schedule<TNeed> schedule, Func<E, bool>? when = null) where R : IHas<TimeProvider>, TNeed
```

Tries again on Err as the schedule says, with what it needs from the environment.

**`when`:** Which errors to retry; all by default.

## `Retry`

```csharp
public static Effect<T, E, R> Retry<T, E, R>(this Effect<T, E, R> effect, Func<RetryContext<E>, Effect<bool, Never, R>> policy)
```

Tries again on Err while the policy, which does its own waiting, returns `true`.

**`policy`:** Decides, after each failed attempt, whether to try again.

## `Retry`

```csharp
public static Effect<T, E, R> Retry<T, E, R>(this Effect<T, E, R> effect, Schedule schedule, Func<E, bool>? when = null) where R : IHas<TimeProvider>
```

Tries again on Err as the schedule says, ending with the last Err.

**`when`:** Which errors to retry; all by default.

