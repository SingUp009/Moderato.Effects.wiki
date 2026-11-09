# `Effect`

Namespace: `Moderato.Effects`

Creates effects whose environment type is inferred.

```csharp
public static class Effect
```

## `All`

```csharp
public static Effect<(T1, T2), E, R> All<T1, T2, E, R>(Effect<T1, E, R> effect1, Effect<T2, E, R> effect2, Concurrency concurrency = default(Concurrency))
```

## `All`

```csharp
public static Effect<(T1, T2, T3), E, R> All<T1, T2, T3, E, R>(Effect<T1, E, R> effect1, Effect<T2, E, R> effect2, Effect<T3, E, R> effect3, Concurrency concurrency = default(Concurrency))
```

## `All`

```csharp
public static Effect<(T1, T2, T3, T4), E, R> All<T1, T2, T3, T4, E, R>(Effect<T1, E, R> effect1, Effect<T2, E, R> effect2, Effect<T3, E, R> effect3, Effect<T4, E, R> effect4, Concurrency concurrency = default(Concurrency))
```

## `All`

```csharp
public static Effect<(T1, T2, T3, T4, T5), E, R> All<T1, T2, T3, T4, T5, E, R>(Effect<T1, E, R> effect1, Effect<T2, E, R> effect2, Effect<T3, E, R> effect3, Effect<T4, E, R> effect4, Effect<T5, E, R> effect5, Concurrency concurrency = default(Concurrency))
```

## `All`

```csharp
public static Effect<(T1, T2, T3, T4, T5, T6), E, R> All<T1, T2, T3, T4, T5, T6, E, R>(Effect<T1, E, R> effect1, Effect<T2, E, R> effect2, Effect<T3, E, R> effect3, Effect<T4, E, R> effect4, Effect<T5, E, R> effect5, Effect<T6, E, R> effect6, Concurrency concurrency = default(Concurrency))
```

## `All`

```csharp
public static Effect<(T1, T2, T3, T4, T5, T6, T7), E, R> All<T1, T2, T3, T4, T5, T6, T7, E, R>(Effect<T1, E, R> effect1, Effect<T2, E, R> effect2, Effect<T3, E, R> effect3, Effect<T4, E, R> effect4, Effect<T5, E, R> effect5, Effect<T6, E, R> effect6, Effect<T7, E, R> effect7, Concurrency concurrency = default(Concurrency))
```

## `All`

```csharp
public static Effect<(T1, T2, T3, T4, T5, T6, T7, T8), E, R> All<T1, T2, T3, T4, T5, T6, T7, T8, E, R>(Effect<T1, E, R> effect1, Effect<T2, E, R> effect2, Effect<T3, E, R> effect3, Effect<T4, E, R> effect4, Effect<T5, E, R> effect5, Effect<T6, E, R> effect6, Effect<T7, E, R> effect7, Effect<T8, E, R> effect8, Concurrency concurrency = default(Concurrency))
```

## `All`

```csharp
public static Effect<T[], E, R> All<T, E, R>(IEnumerable<Effect<T, E, R>> effects, Concurrency concurrency = default(Concurrency))
```

Runs the effects and collects their values; the first failure cancels the rest and is the outcome unless an independent defect outranks it.

**`effects`:** The descriptions, copied and validated when the group is built; execution remains deferred.

**`concurrency`:** How they run; sequential by default, which keeps non-thread-safe services safe.

**Returns:** An effect whose value holds every value, in input order.

## `AllErrors`

```csharp
public static Effect<T[], E[], R> AllErrors<T, E, R>(IEnumerable<Effect<T, E, R>> effects, Concurrency concurrency = default(Concurrency))
```

Runs every effect and collects all errors, as validation needs; a defect still cancels the rest.

**`effects`:** The descriptions, copied and validated when the group is built; execution remains deferred.

**`concurrency`:** How they run; sequential by default.

**Returns:** Every value, or every error, in input order.

## `AllSettled`

```csharp
public static Effect<Exit<T, E>[], Never, R> AllSettled<T, E, R>(IEnumerable<Effect<T, E, R>> effects, Concurrency concurrency = default(Concurrency))
```

Runs every effect to the end and collects how each ended, an Err made from the caller's cancellation included.

**`effects`:** The descriptions, copied and validated when the group is built; execution remains deferred.

**`concurrency`:** How they run; sequential by default.

**Returns:** An effect whose value holds each effect's exit, in input order.

## `Gen`

```csharp
public static Effect<T, E, R> Gen<T, E, R>(Func<Scope<E, R>, ValueTask<T>> body)
```

An effect that runs the block on each run; type the parameter, as in `Effect.Gen(async (Scope<AppError, R> scope) => ...)`.

## `Race`

```csharp
public static Effect<T, E, R> Race<T, E, R>(Effect<T, E, R> first, Effect<T, E, R> second)
```

Takes the first effect to succeed and cancels the other; if both fail the first failure wins, and a defect ends the race.

## `RaceFirst`

```csharp
public static Effect<T, E, R> RaceFirst<T, E, R>(Effect<T, E, R> first, Effect<T, E, R> second)
```

Takes the first effect to finish, Ok or not, and cancels the other; a loser's defect still outranks it.

## `Sleep`

```csharp
public static Effect<Unit, Never, R> Sleep<R>(TimeSpan duration) where R : IHas<TimeProvider>
```

Waits for the duration on the environment's clock, cut short by cancellation.

**`duration`:** How long, ≤ about 49.7 days; `TimeSpan Timeout.InfiniteTimeSpan` waits until canceled.

