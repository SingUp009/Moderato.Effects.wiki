# `Schedule<TNeed>`

Namespace: `Moderato.Effects`

A [`Schedule`](Moderato.Effects.Schedule) needing `TNeed`, not derived from it so the need cannot be dropped.

```csharp
public sealed class Schedule<TNeed>
```

## `During`

```csharp
public Schedule<TNeed> During(TimeSpan total)
```

## `UpTo`

```csharp
public Schedule<TNeed> UpTo(int times)
```

## `WithMaxDelay`

```csharp
public Schedule<TNeed> WithMaxDelay(TimeSpan max)
```

