# `EffectHostedServiceException`

Namespace: `Moderato.Effects.Hosting`

An effect ended abnormally at the Host boundary.

```csharp
public sealed class EffectHostedServiceException
```

Base type: `Exception`

## `Exit`

```csharp
public ExitCase Exit { get; }
```

The original Die, including suppressed failures, or the independent Interrupted.

