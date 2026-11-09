# `EffectRecordingSnapshot`

Namespace: `Moderato.Effects`

A frozen view of retained executions started during one recording.

```csharp
public sealed class EffectRecordingSnapshot
```

## `Dropped`

```csharp
public long Dropped { get; }
```

## `Elapsed`

```csharp
public TimeSpan Elapsed { get; }
```

Elapsed real time since recording began.

## `Entries`

```csharp
public IReadOnlyList<EffectRecordingEntry> Entries { get; }
```

## `Evicted`

```csharp
public long Evicted { get; }
```

## `IsComplete`

```csharp
public bool IsComplete { get; }
```

Whether no entries were dropped or evicted from this recording.

