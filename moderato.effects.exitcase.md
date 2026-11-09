# `ExitCase`

Namespace: `Moderato.Effects`

How a scope finished, untyped; passed to release actions.

```csharp
public struct ExitCase
```

Implements: `IUnion`

## `ExitCase`

```csharp
public ExitCase()
```

## `ExitCase`

```csharp
public ExitCase(Die value)
```

## `ExitCase`

```csharp
public ExitCase(Failed value)
```

## `ExitCase`

```csharp
public ExitCase(Interrupted value)
```

## `ExitCase`

```csharp
public ExitCase(Succeeded value)
```

## `HasValue`

```csharp
public bool HasValue { get; }
```

Whether this contains a non-null case.

## `TryGetValue`

```csharp
public bool TryGetValue(out Die? die)
```

## `TryGetValue`

```csharp
public bool TryGetValue(out Failed? failed)
```

## `TryGetValue`

```csharp
public bool TryGetValue(out Interrupted? interrupted)
```

## `TryGetValue`

```csharp
public bool TryGetValue(out Succeeded? succeeded)
```

## `Value`

```csharp
public readonly object? Value { get; }
```

