# `Fiber<T, E, R>`

Namespace: `Moderato.Effects`

Forked work that its parent's scope cancels and awaits when it ends; its defect fails the parent, and its Err shows only through [`Effect<T, E, R> Fiber<T, E, R>.Join()`](Moderato.Effects.Fiber%5BT%2C%20E%2C%20R%5D) or, if unjoined, the run's diagnostic handler.

```csharp
public sealed class Fiber<T, E, R>
```

## `Join`

```csharp
public Effect<T, E, R> Join()
```

Waits for the fiber and takes on its outcome; canceling the wait leaves the fiber running, and a defect that failed the parent comes without the suppressed failures the parent already keeps.

