# `Schedule`

Namespace: `Moderato.Effects`

When and how often `Retry` and `Repeat` try again, regardless of errors or values; without [`Schedule Schedule.UpTo(int times)`](moderato.effects.schedule) or [`Schedule Schedule.During(TimeSpan total)`](moderato.effects.schedule) it has no limit.

```csharp
public sealed class Schedule
```

## `During`

```csharp
public Schedule During(TimeSpan total)
```

Stops once `total` has passed since the first attempt, checked before each wait, so it is not a strict limit.

## `Exponential`

```csharp
public static Schedule Exponential(TimeSpan baseDelay, double factor = 2)
```

Waits `baseDelay`, then multiplies the wait by `factor` each time.

**`factor`:** How much each wait grows, ≥ 1.

## `Immediately`

```csharp
public static Schedule Immediately { get; }
```

Tries again without waiting.

## `Jittered`

```csharp
public Schedule<IHas<Random>> Jittered()
```

Spreads each wait randomly over 80–120% so clients do not retry in step; needs `IHas<Random>`.

## `Spaced`

```csharp
public static Schedule Spaced(TimeSpan delay)
```

Waits the same time before each new try.

## `UpTo`

```csharp
public Schedule UpTo(int times)
```

Tries again at most `times` times: for Retry, up to `times` + 1 attempts in all.

## `WithMaxDelay`

```csharp
public Schedule WithMaxDelay(TimeSpan max)
```

Never waits longer than `max`.

