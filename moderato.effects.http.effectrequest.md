# `EffectRequest`

Namespace: `Moderato.Effects.Http`

Runs effects with the current request token and request-owned diagnostics.

```csharp
public sealed class EffectRequest
```

Implements: `IDisposable`

## `Dispose`

```csharp
public void Dispose()
```

Disconnects diagnostics; subsequent runs are rejected.

## `RunAsync`

```csharp
public ValueTask<Result<T, E>> RunAsync<T, E, R>(Effect<T, E, R> effect, R environment)
```

Awaits execution and cleanup, returning typed results or propagating an abnormal exit.

**`environment`:** The environment, whose lifetime must cover execution and cleanup.

**Returns:** The successful value or typed error. Defects and unrequested interruptions fail with EffectHttpException.

