# `Effect<R>`

Namespace: `Moderato.Effects`

Creates effects for the environment `R`.

```csharp
public static class Effect<R>
```

## `Access`

```csharp
public static Effect<T, Never, R> Access<T>(Func<R, T> read)
```

An effect that reads from the environment on each run; exceptions are defects.

## `AccessAsync`

```csharp
public static Effect<T, Never, R> AccessAsync<T>(Func<R, CancellationToken, ValueTask<T>> read)
```

An effect that runs asynchronous code against the environment on each run; exceptions are defects.

## `Async`

```csharp
public static Effect<T, Never, R> Async<T>(Func<CancellationToken, ValueTask<T>> body)
```

An effect that runs asynchronous code on each run; exceptions are defects.

## `Env`

```csharp
public static Effect<R, Never, R> Env { get; }
```

## `Fail`

```csharp
public static Effect<Never, E, R> Fail<E>(E error)
```

An effect that fails with the error; name its type, as in `Fail<AppError>(new NotFound(id))`.

## `FromResult`

```csharp
public static Effect<T, E, R> FromResult<T, E>(Result<T, E> result)
```

An effect that ends in the result.

**Throws `System.InvalidOperationException`:** The result is `default`.

## `FromResultAsync`

```csharp
public static Effect<T, E, R> FromResultAsync<T, E>(Func<CancellationToken, ValueTask<Result<T, E>>> body)
```

An effect that runs asynchronous code returning a Result on each run; exceptions are defects.

## `Succeed`

```csharp
public static Effect<T, Never, R> Succeed<T>(T value)
```

An effect that succeeds with the value, computed once when this is called.

## `Sync`

```csharp
public static Effect<T, Never, R> Sync<T>(Func<T> body)
```

An effect that runs synchronous code on each run; exceptions are defects.

## `Try`

```csharp
public static Effect<T, E, R> Try<T, E>(Func<T> body, Func<Exception, E> map)
```

A try/catch that turns any exception into the error, like `Result.Try`.

## `Try`

```csharp
public static Effect<T, E, R> Try<TException, T, E>(Func<T> body, Func<TException, E> map) where TException : Exception
```

A typed try/catch: `TException` becomes the error, anything else is a defect.

## `TryAsync`

```csharp
public static Effect<T, E, R> TryAsync<T, E>(Func<CancellationToken, ValueTask<T>> body, Func<Exception, E> map)
```

The asynchronous form of [`Effect<T, E, R> Effect<R>.Try<T, E>(Func<T> body, Func<Exception, E> map)`](Moderato.Effects.Effect%5BR%5D).

## `TryAsync`

```csharp
public static Effect<T, E, R> TryAsync<TException, T, E>(Func<CancellationToken, ValueTask<T>> body, Func<TException, E> map) where TException : Exception
```

The asynchronous form of [`Effect<T, E, R> Effect<R>.Try<TException, T, E>(Func<T> body, Func<TException, E> map)`](Moderato.Effects.Effect%5BR%5D).

