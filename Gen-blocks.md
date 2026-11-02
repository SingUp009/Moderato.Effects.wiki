# Gen blocks

A Gen block writes an effect as an ordinary `async` lambda. It is the main way to write effects; LINQ query syntax suits short chains (see [Operators](Operators)).

```csharp
static Effect<Profile, AppError, R> GetUserProfile<R>(int id) where R : IHas<IUserRepository>, IHas<TimeProvider> =>
    Scope<AppError, R>.Gen(async scope =>
    {
        var user = await scope.Run(FindUser<R>(id));       // an Err ends the block here
        if (!user.IsActive) throw scope.Fail(new Forbidden("inactive"));
        var now = scope.Env.Resolve<TimeProvider>().GetUtcNow();
        return new Profile(user.Name, now);
    });
```

There are two ways to start one, so that `T` is inferred:

```csharp
Scope<AppError, R>.Gen(async scope => ...);                    // E and R from the Scope type
Effect.Gen(async (Scope<AppError, R> scope) => ...);           // E and R from the parameter's type
```

Each run calls the lambda again with a new scope. Variables captured from outside the lambda are shared between runs.

## The scope

| Member | Does |
|---|---|
| `await scope.Run(effect)` | Runs an effect and returns its value. An Err ends the block. |
| `scope.Get(result)` | Returns the value of a `Result`. An Err ends the block. No `await`. |
| `throw scope.Fail(error)` | Ends the block with the error. |
| `await scope.Acquire(resource)` | Acquires a resource, released when the block ends (see [Resources](Resources)). |
| `await scope.Fork(effect)` | Starts a fiber, canceled and awaited when the block ends (see [Concurrency](Concurrency)). |
| `scope.Defer(exit => ...)` | Registers a release action that runs when the block ends. |
| `scope.Env` | The environment. |
| `scope.CancellationToken` | The token of the current run. |

`Run`, `Get` and `Acquire` also accept an effect, result or resource whose error is one case of the block's error union, such as an `Effect<User, NotFound, R>` in a `Scope<AppError, R>` block.

`Fail` throws by itself; `throw` in front of it tells the compiler that the code after it does not run, so null checks and return paths work:

```csharp
var user = await repository.FindAsync(id, scope.CancellationToken);
return user ?? throw scope.Fail(new NotFound(id));
```

## How an Err ends the block

When an Err appears, the scope throws a `ScopeFailure` to unwind the block. `finally` blocks and `using` declarations still run, and the block's result is that Err.

- The first Err is always the result. Even if code catches the `ScopeFailure` and returns normally, the block does not become Ok.
- After an Err, every later `Run`, `Get`, `Acquire` and `Fork` ends the block again at once, so no further side effects run.
- So `scope.Run` inside `finally` does not run after an Err (MEFF302). Write cleanup with `scope.Defer` or a resource:

```csharp
var tx = await scope.Run(BeginTransaction<R>());
scope.Defer(exit => exit is Succeeded ? Commit<R>(tx) : Rollback<R>(tx));
```

Release actions run when the block ends, in reverse order of registration, and receive how the block ended as an `ExitCase` (`Succeeded`, `Failed`, `Die` or `Interrupted`).

## Exceptions and try/catch

The lambda is ordinary C#. You do not need `try`/`catch` for expected errors, but you may write it.

- An exception from ordinary code is a defect (`Die`). To make it an expected error, wrap the call: `scope.Get(Result.Try(...))` or `await scope.Run(Effect<R>.TryAsync(...))`.
- A `catch` for a specific type, such as `catch (JsonException)`, is safe.
- A catch-all `catch` would also catch `ScopeFailure`. Filter it out (MEFF301):

```csharp
try { ... }
catch (Exception ex) when (ex is not ScopeFailure) { ... }
```

- Do not use the scope inside a lambda passed to `Result.Try`: it does not know `ScopeFailure` and would turn it into an ordinary Err (MEFF303).
- If a `catch` throws a different exception, that exception is the result (`Die`) and the first Err is kept as context.

## Rules for the scope

The analyzers report most of these at compile time; the runtime enforces the rest.

- **Await every step** (MEFF310). A step left running when the block ends would race the block's releases. When the body finishes, the block captures steps whose results have not been read, cancels unfinished ones and waits before releasing resources. An Err or defect from a captured step is retained even if an adapter reads it later.
- **One flow at a time.** Using the scope from two flows at once throws `InvalidOperationException`. To run effects in parallel, use `scope.Run(Effect.All(..., Concurrency.Parallel))`.
- **Only inside its own block.** Using it after the block has ended, or from a nested Gen block, throws `InvalidOperationException` (MEFF303, MEFF304). To fail the outer block from a nested one, run the nested block with the outer scope: `await scope.Run(inner)`.
- **Loops.** `Acquire`, `Defer` and `Fork` on the outer scope hold every resource until the block ends (MEFF305). Use a nested Gen block or `resource.Use` per iteration.
- **Do not block.** `.Result`, `.Wait()` and `GetAwaiter().GetResult()` block the thread (MEFF306).

A defect already awaited and caught by the body stays handled, even if the step had previously been queued as unobserved.

**Known issue:** an eager `AsTask` or `Preserve` adapter can read a failed source before the body finishes, even if the resulting Task is discarded. That earlier observation can still hide a defect ([#295](https://github.com/SingUp009/Moderato.Effects/issues/295)). Always await the adapter result.

What is guaranteed: a block never turns an Err into Ok, at run time. That no side effect runs after an Err holds as long as `ScopeFailure` is not swallowed; the analyzers cover that part.

## Threads

`await` inside a Gen block behaves like any `await`: it returns to the original context. The library itself uses `ConfigureAwait(false)`.
