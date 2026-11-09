# `EffectTracker`

Namespace: `Moderato.Effects`

Lists active scope, fiber and resource lifetimes for debugging.

```csharp
public static class EffectTracker
```

## `EnableStackTrace`

```csharp
public static bool EnableStackTrace { get; set; }
```

Captures stack traces for new tracked lifetimes; disabled by default.

## `EnableTracking`

```csharp
public static bool EnableTracking { get; set; }
```

Tracks new lifetimes; disabling clears the current registry.

## `GetSnapshot`

```csharp
public static EffectTrackingState[] GetSnapshot()
```

Returns active metadata ordered by ID, without retaining the tracked objects.

**Returns:** A snapshot; concurrent starts and completions may change the registry.

## `Record`

```csharp
public static EffectRecording Record(int capacity = 2048)
```

Starts bounded execution recording independently of the active-lifetime snapshot.

