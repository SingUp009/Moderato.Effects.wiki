# `IUnionRest<TSelf, TSource, TCase>`

Namespace: `Moderato.Effects`

A union `TSelf` holding every case of `TSource` except `TCase`, generated for `[RestOf<E>]` unions.

```csharp
public interface IUnionRest<TSelf, TSource, TCase> where TSelf : IUnionRest<TSelf, TSource, TCase>
```

## `TrySplit`

```csharp
bool TrySplit(TSource source, out TCase caught, out TSelf rest)
```

Splits the full union into the case left out, or the rest.

**`rest`:** The rest, when the union holds any other case.

**Returns:** True if the union holds the case left out.

