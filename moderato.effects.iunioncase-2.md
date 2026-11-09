# `IUnionCase<TSelf, TCase>`

Namespace: `Moderato.Effects`

A union `TSelf` with case `TCase`, generated for `[Error]` unions.

```csharp
public interface IUnionCase<TSelf, TCase> where TSelf : IUnionCase<TSelf, TCase>
```

## `From`

```csharp
TSelf From(TCase value)
```

Widens a case to the union.

## `TryGet`

```csharp
bool TryGet(TSelf self, out TCase value)
```

