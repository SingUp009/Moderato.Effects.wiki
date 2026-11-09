# `Failed`

Namespace: `Moderato.Effects`

The scope finished with an expected error.

**`Error`:** The type-erased error, a union unwrapped to its case.

```csharp
public sealed record Failed
```

Implements: `IEquatable<Failed>`

## `Failed`

```csharp
public Failed(object? Error)
```

The scope finished with an expected error.

**`Error`:** The type-erased error, a union unwrapped to its case.

## `Deconstruct`

```csharp
public void Deconstruct(out object? Error)
```

## `Equals`

```csharp
public bool Equals(Failed? other)
```

## `Equals`

```csharp
public override bool Equals(object? obj)
```

## `Error`

```csharp
public object? Error { get; init; }
```

The type-erased error, a union unwrapped to its case.

## `GetHashCode`

```csharp
public override int GetHashCode()
```

## `ToString`

```csharp
public override string ToString()
```

## `op_Equality`

```csharp
public static bool operator ==(Failed? left, Failed? right)
```

## `op_Inequality`

```csharp
public static bool operator !=(Failed? left, Failed? right)
```

