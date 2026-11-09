# `Relation`

Namespace: `Moderato.Effects`

How a suppressed failure relates to the outcome that was kept.

```csharp
public enum Relation
```

## `Consequence`

```csharp
Consequence = 2
```

It was classified as a consequence of cancellation when observed.

## `Parallel`

```csharp
Parallel = 1
```

It came from independent work, such as a parallel sibling.

## `Sequential`

```csharp
Sequential = 0
```

It came from a sequential part of the computation, such as its body or release.

