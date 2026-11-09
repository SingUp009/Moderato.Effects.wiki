# `EffectDiagnostics`

Namespace: `Moderato.Effects`

Receives failures no outcome can carry, for diagnostics only.

```csharp
public static class EffectDiagnostics
```

## `UnobservedFailureHandler`

```csharp
public static Action<ExitCase>? UnobservedFailureHandler { get; set; }
```

Receives each unobserved [`Die`](moderato.effects.die) or [`Failed`](moderato.effects.failed); `null` restores the `TextWriter Console.Error` default, and handler exceptions are ignored.

