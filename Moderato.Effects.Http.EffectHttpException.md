# `EffectHttpException`

Namespace: `Moderato.Effects.Http`

Preserves a defect or unexpected interruption at the HTTP boundary.

```csharp
public sealed class EffectHttpException
```

Base type: `Exception`

## `Exit`

```csharp
public ExitCase Exit { get; }
```

The original exit, including retained failure information.

