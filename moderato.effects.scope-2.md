# `Scope<E, R>`

Namespace: `Moderato.Effects`

The handle a Gen block runs effects with, used only in its own block from one flow at a time.

```csharp
public sealed class Scope<E, R>
```

## `Acquire`

```csharp
public ValueTask<T> Acquire<T>(Resource<T, E, R> resource)
```

Acquires a resource, released in reverse order when the block ends; an Err ends the block.

## `CancellationToken`

```csharp
public CancellationToken CancellationToken { get; }
```

The token the block runs with.

## `Defer`

```csharp
public void Defer(Func<ExitCase, Effect<Unit, Never, R>> release)
```

Registers a release action that runs when the block ends, in reverse order.

## `Env`

```csharp
public R Env { get; }
```

The environment the block runs with.

## `Fail`

```csharp
public Exception Fail(E error)
```

Ends the block with the error; write `throw scope.Fail(error)` for flow analysis.

**Returns:** Never returns.

## `Fork`

```csharp
public ValueTask<Fiber<T, F, R>> Fork<T, F>(Effect<T, F, R> effect)
```

Starts the effect as a fiber that the block cancels and awaits when it ends.

**Returns:** The fiber; get its outcome with `scope.Run(fiber.Join())`.

## `Gen`

```csharp
public static Effect<T, E, R> Gen<T>(Func<Scope<E, R>, ValueTask<T>> body)
```

An effect that runs the block each time it runs.

## `Get`

```csharp
public T Get<T>(Result<T, E> result)
```

Returns the value of a result; an Err ends the block.

## `Run`

```csharp
public ValueTask<T> Run<T>(Effect<T, E, R> effect)
```

Runs an effect and returns its value; an Err ends the block.

