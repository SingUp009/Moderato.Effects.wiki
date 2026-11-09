# `ScopeFailure`

Namespace: `Moderato.Effects`

Unwinds a Gen block on an Err; do not catch it, or exclude it with `when (ex is not ScopeFailure)`.

```csharp
public sealed class ScopeFailure
```

Base type: `Exception`

## `Error`

```csharp
public object? Error { get; }
```

The error that ended the Gen block.

