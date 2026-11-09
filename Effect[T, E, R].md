# `Effect<T, E, R>`

Namespace: `Moderato.Effects`

A lazy, rerunnable description of work that needs `R` and ends with `T` or `E`; `default` is invalid.

**Remarks:** Equality and hash codes depend on internal representation and do not establish equivalent computations.

```csharp
public readonly struct Effect<T, E, R>
```

## `Effect`

```csharp
public Effect()
```

## `AndThen`

```csharp
public Effect<U, E, R> AndThen<U>(Func<T, Effect<U, E, R>> binder)
```

## `AndThrough`

```csharp
public Effect<T, E, R> AndThrough<U>(Func<T, Effect<U, E, R>> check)
```

Runs a check on the value and keeps the value if the check succeeds.

## `Attempt`

```csharp
public Effect<Result<T, E>, Never, R> Attempt()
```

Makes the error a value to match on instead of short-circuiting.

## `Catch`

```csharp
public Effect<T, F, R> Catch<TCase, F>(Func<TCase, Effect<T, F, R>> handler) where F : IUnionRest<F, E, TCase>
```

Handles one case and narrows the error to the `[RestOf<E>]` union of the remaining cases.

## `Fork`

```csharp
public Resource<Fiber<T, E, R>, Never, R> Fork()
```

A resource running the effect as a fiber, canceled and awaited on release (in a Gen block, use [`ValueTask<Fiber<T, F, R>> Scope<E, R>.Fork<T, F>(Effect<T, F, R> effect)`](Scope%5BE%2C%20R%5D)).

## `Map`

```csharp
public Effect<U, E, R> Map<U>(Func<T, U> mapper)
```

## `MapErr`

```csharp
public Effect<T, F, R> MapErr<F>(Func<E, F> mapper)
```

## `Match`

```csharp
public Effect<U, Never, R> Match<U>(Func<T, U> ok, Func<E, U> err)
```

## `OnThreadPool`

```csharp
public Effect<T, E, R> OnThreadPool()
```

Starts the effect on the thread pool, so CPU-bound work does not hold up the caller.

## `OrElse`

```csharp
public Effect<T, F, R> OrElse<F>(Func<E, Effect<T, F, R>> binder)
```

Recovers from the error with the next effect.

## `Provide`

```csharp
public Effect<T, E, R2> Provide<R2>(Func<R2, R> build)
```

Runs with an environment built from a wider one.

## `RunAsync`

```csharp
public ValueTask<Result<T, E>> RunAsync(R environment, CancellationToken cancellationToken = default(CancellationToken))
```

Runs the effect, rethrowing defects as thrown and the caller's cancellation as `OperationCanceledException`.

**`cancellationToken`:** Cancels the run, which sees a token derived from it.

## `RunAsync`

```csharp
public ValueTask<Result<T, E>> RunAsync(R environment, CancellationToken cancellationToken, EffectRunOptions options)
```

Runs the effect with diagnostics scoped to this execution.

## `RunExitAsync`

```csharp
public ValueTask<Exit<T, E>> RunExitAsync(R environment, CancellationToken cancellationToken = default(CancellationToken))
```

Runs the effect and returns how it ended, without throwing.

**`cancellationToken`:** Cancels the run, which sees a token derived from it.

## `RunExitAsync`

```csharp
public ValueTask<Exit<T, E>> RunExitAsync(R environment, CancellationToken cancellationToken, EffectRunOptions options)
```

Runs the effect with scoped diagnostics and returns how it ended.

## `SUPPRESSED_DATA_KEY`

```csharp
public const string SUPPRESSED_DATA_KEY = "Moderato.Effects.Suppressed"
```

The `IDictionary Exception.Data` key holding a rethrown defect's suppressed failures.

## `Tap`

```csharp
public Effect<T, E, R> Tap(Action<T> action)
```

## `TapErr`

```csharp
public Effect<T, E, R> TapErr(Action<E> action)
```

## `TapErr`

```csharp
public Effect<T, E, R> TapErr<U>(Func<E, Effect<U, Never, R>> action)
```

Runs an effect on the error, retaining the error if observation fails.

**Returns:** An effect with the original outcome when observation succeeds.

## `UnwrapOr`

```csharp
public Effect<T, Never, R> UnwrapOr(T fallback)
```

## `UnwrapOrElse`

```csharp
public Effect<T, Never, R> UnwrapOrElse(Func<E, T> fallback)
```

## `Widen`

```csharp
public Effect<T, F, R> Widen<F>() where F : IUnionCase<F, E>
```

Widens the error to a union that has it as a case.

## `WidenEnv`

```csharp
public Effect<T, E, R2> WidenEnv<R2>() where R2 : R
```

Runs with an environment that provides at least what this effect needs.

## `WithName`

```csharp
public Effect<T, E, R> WithName(string name, string file = "", int line = 0)
```

Names an operation in execution recordings without changing its work.

## `op_Implicit`

```csharp
public static implicit operator Effect<T, E, R>(Effect<Never, E, R> effect)
```

An effect that cannot succeed can stand in for one with any value type.

## `op_Implicit`

```csharp
public static implicit operator Effect<T, E, R>(Effect<T, Never, R> effect)
```

An effect that cannot fail can stand in for one with any error type.

## `op_Implicit`

```csharp
public static implicit operator Effect<T, E, R>(Result<T, E> result)
```

An effect that ends in the result.

