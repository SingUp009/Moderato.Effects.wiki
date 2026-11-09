# `IEffectDiagnostics`

Namespace: `Moderato.Effects.Hosting`

Receives unobserved failures from effects started by one Host.

```csharp
public interface IEffectDiagnostics
```

## `Report`

```csharp
void Report(ExitCase failure)
```

Reports a failure without changing the effect's result.

**Remarks:** Calls may be concurrent. Implementations must be thread-safe.

