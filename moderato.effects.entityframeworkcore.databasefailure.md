# `DatabaseFailure`

Namespace: `Moderato.Effects.EntityFrameworkCore`

A database failure or an unconfirmed commit. `default` is invalid.

```csharp
public struct DatabaseFailure
```

Implements: `IUnion`

## `DatabaseFailure`

```csharp
public DatabaseFailure()
```

## `DatabaseFailure`

```csharp
public DatabaseFailure(CommitNotConfirmed value)
```

## `DatabaseFailure`

```csharp
public DatabaseFailure(ConstraintViolation value)
```

## `DatabaseFailure`

```csharp
public DatabaseFailure(OptimisticConcurrencyConflict value)
```

## `DatabaseFailure`

```csharp
public DatabaseFailure(UnclassifiedDatabaseFailure value)
```

## `Cause`

```csharp
public Exception Cause { get; }
```

## `Value`

```csharp
public readonly object? Value { get; }
```

