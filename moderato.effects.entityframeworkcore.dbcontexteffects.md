# `DbContextEffects`

Namespace: `Moderato.Effects.EntityFrameworkCore`

Connects EF saves to the current effect scope.

```csharp
public static class DbContextEffects
```

## `SaveChangesAsync`

```csharp
public static ValueTask<int> SaveChangesAsync<E, R>(this DbContext context, Scope<E, R> scope, TryMapDatabaseFailure<E>? saveFailure = null)
```

Saves changes and maps selected update failures to the scope's error.

