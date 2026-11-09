# `EffectsHostingOptions`

Namespace: `Moderato.Effects.Hosting`

Configures the diagnostics owned by one Host.

```csharp
public sealed class EffectsHostingOptions
```

## `EffectsHostingOptions`

```csharp
public EffectsHostingOptions()
```

## `Diagnostics`

```csharp
public Func<IServiceProvider, IEffectDiagnostics> Diagnostics { get; set; }
```

Creates the Host-owned diagnostic implementation from root services.

**Remarks:** The container disposes the returned implementation. Do not resolve scoped services here.

