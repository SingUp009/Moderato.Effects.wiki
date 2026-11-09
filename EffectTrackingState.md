# `EffectTrackingState`

Namespace: `Moderato.Effects`

Immutable debug metadata that holds no tracked object, environment or result.

```csharp
public sealed class EffectTrackingState
```

## `Id`

```csharp
public long Id { get; }
```

The process-local tracking identifier.

## `Kind`

```csharp
public EffectTrackingKind Kind { get; }
```

The lifetime being tracked.

## `StackTrace`

```csharp
public string? StackTrace { get; }
```

The captured start stack, or null when stack capture was disabled.

## `StartedAt`

```csharp
public DateTimeOffset StartedAt { get; }
```

The UTC time when tracking began.

## `TypeName`

```csharp
public string TypeName { get; }
```

The internal lifetime owner's type name.

