# `EffectsHttpServiceCollectionExtensions`

Namespace: `Moderato.Effects.Http`

Registers request-scoped effect execution with ASP.NET Core.

```csharp
public static class EffectsHttpServiceCollectionExtensions
```

## `AddEffectsHttp`

```csharp
public static IServiceCollection AddEffectsHttp(this IServiceCollection services)
```

Connects effects to request cancellation and standard logging.

