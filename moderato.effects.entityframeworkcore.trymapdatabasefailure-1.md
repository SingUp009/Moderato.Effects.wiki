# `TryMapDatabaseFailure<E>`

Namespace: `Moderato.Effects.EntityFrameworkCore`

Maps a database failure to an application error.

**`error`:** The application error, read only when this returns true.

```csharp
public delegate bool TryMapDatabaseFailure<E>(DatabaseFailure failure, out E error)
```

