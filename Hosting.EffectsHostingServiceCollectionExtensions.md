# `EffectsHostingServiceCollectionExtensions`

Namespace: `Moderato.Effects.Hosting`

Registers effects and diagnostics with a Generic Host.

```csharp
public static class EffectsHostingServiceCollectionExtensions
```

## `AddEffectHostedService`

```csharp
public static IServiceCollection AddEffectHostedService<E, R>(this IServiceCollection services, Effect<Unit, E, R> effect, Func<IServiceProvider, R> environment, Func<E, R, CancellationToken, ValueTask> onError)
```

Runs one effect with its own asynchronous DI scope and a required typed error handler.

**`environment`:** Creates its environment from execution-scoped services.

**`onError`:** Handles a root Err before the environment is disposed.

## `AddEffectsHosting`

```csharp
public static IServiceCollection AddEffectsHosting(this IServiceCollection services, Action<EffectsHostingOptions> configure)
```

Configures a Host-owned diagnostic implementation.

**`configure`:** Selects the diagnostic factory; the last registration wins.

