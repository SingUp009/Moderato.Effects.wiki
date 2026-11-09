# `EffectRecordingEntry`

Namespace: `Moderato.Effects`

Copied execution metadata; application objects and error values are not retained.

```csharp
public sealed class EffectRecordingEntry
```

## `AcquiredBy`

```csharp
public long? AcquiredBy { get; }
```

## `BodyDetail`

```csharp
public string? BodyDetail { get; }
```

## `BodyState`

```csharp
public string? BodyState { get; }
```

## `Detail`

```csharp
public string? Detail { get; }
```

## `Elapsed`

```csharp
public TimeSpan Elapsed { get; }
```

Elapsed through snapshot capture while running, fixed at completion; includes waits and cleanup.

## `EndOffset`

```csharp
public TimeSpan? EndOffset { get; }
```

Monotonic completion offset, or null when completion has not been observed.

## `Id`

```csharp
public long Id { get; }
```

## `Kind`

```csharp
public string Kind { get; }
```

## `Location`

```csharp
public string? Location { get; }
```

## `Name`

```csharp
public string Name { get; }
```

## `OwnerId`

```csharp
public long? OwnerId { get; }
```

## `ParentId`

```csharp
public long? ParentId { get; }
```

## `SpanId`

```csharp
public string? SpanId { get; }
```

This boundary's span ID, or its nearest traced parent for recording-only operations.

## `StartOffset`

```csharp
public TimeSpan StartOffset { get; }
```

Monotonic offset from recording start to this boundary's start.

## `State`

```csharp
public string State { get; }
```

The boundary outcome; resources include their release outcome.

## `TraceId`

```csharp
public string? TraceId { get; }
```

The surrounding trace ID, if a tracing context was available at start.

