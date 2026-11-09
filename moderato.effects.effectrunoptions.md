# `EffectRunOptions`

Namespace: `Moderato.Effects`

Configures diagnostics for one execution and its children.

```csharp
public sealed class EffectRunOptions
```

## `EffectRunOptions`

```csharp
public EffectRunOptions()
```

## `UnobservedFailureHandler`

```csharp
public Action<ExitCase>? UnobservedFailureHandler { get; init; }
```

Receives unobserved failures; null uses the global diagnostic handler.

**Remarks:** May be called concurrently; handler exceptions do not change the result.

