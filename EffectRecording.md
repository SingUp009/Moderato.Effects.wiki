# `EffectRecording`

Namespace: `Moderato.Effects`

Records bounded execution trees without retaining application values.

```csharp
public sealed class EffectRecording
```

Implements: `IDisposable`

## `Dispose`

```csharp
public void Dispose()
```

Stops capturing new roots; already captured executions can still finish.

## `GetSnapshot`

```csharp
public EffectRecordingSnapshot GetSnapshot()
```

Copies retained metadata and timing at one monotonic capture instant.

## `GetTree`

```csharp
public string GetTree()
```

Returns a coherent tree containing active and retained completed executions.

