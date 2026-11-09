# `EffectTrackingKind`

Namespace: `Moderato.Effects`

The lifetime observed by the tracker.

```csharp
public enum EffectTrackingKind
```

## `Fiber`

```csharp
Fiber = 1
```

A forked effect that has not completed.

## `Resource`

```csharp
Resource = 2
```

A successful Resource.Make acquisition whose release has not completed.

## `Scope`

```csharp
Scope = 0
```

A Gen block or Resource.Use, including its cleanup.

