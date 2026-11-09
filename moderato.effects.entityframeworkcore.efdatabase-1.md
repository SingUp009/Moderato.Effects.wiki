# `EfDatabase<R>`

Namespace: `Moderato.Effects.EntityFrameworkCore`

Runs effects in an owned EF context and transaction.

```csharp
public static class EfDatabase<R>
```

## `Transaction`

```csharp
public static Effect<T, E, R> Transaction<TContext, T, E, RBody>(Func<R, IDbContextFactory<TContext>> contexts, Func<R, TContext, RBody> environment, Effect<T, E, RBody> body, TryMapDatabaseFailure<E>? commitFailure = null) where TContext : DbContext where E : IUnionCase<E, DatabaseFailure>
```

Commits a successful body after its children and releases have completed.

**`contexts`:** The borrowed context factory.

**Returns:** An effect retaining unconfirmed commits in its error union.

