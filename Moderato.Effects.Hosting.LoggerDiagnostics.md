# `LoggerDiagnostics`

Namespace: `Moderato.Effects.Hosting`

Reports diagnostics through the Host's standard logging providers.

```csharp
public sealed class LoggerDiagnostics
```

Implements: [`IEffectDiagnostics`](Moderato.Effects.Hosting.IEffectDiagnostics)

## `LoggerDiagnostics`

```csharp
public LoggerDiagnostics(ILoggerFactory loggerFactory)
```

Uses the factory without taking ownership of it.

## `Report`

```csharp
public void Report(ExitCase failure)
```

