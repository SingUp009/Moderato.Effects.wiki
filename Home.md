# Moderato.Effects

An effect system for C# on .NET 11 and C# 15 unions, modeled on [Effect](https://effect.website).

`Effect<T, E, R>` is a lazy description of work. It succeeds with `T`, fails with an expected error `E`, and needs an environment `R`. The described work runs only when you execute the effect, and every run starts over, so time limits, retries and concurrency compose like ordinary operators.

> **Preview:** .NET 11 is in preview, and so is this library. This guide follows main; the [Unreleased changelog](https://github.com/SingUp009/Moderato.Effects/blob/main/CHANGELOG.md) can describe fixes newer than the published package.

## Guide

1. [Getting started](Getting-started): install, write and run a first effect
2. [Gen blocks](Gen-blocks): write effects as `async` code
3. [Operators](Operators): transform, chain and recover
4. [Error unions](Error-unions): `[Error]`, `[RestOf<E>]` and removing cases with `Catch`
5. [Environments](Environments): `IHas<T>`, `[Environment]` and dependency injection
6. [Resources](Resources): acquire and release safely
7. [Time](Time): `Sleep`, `Timeout` and the clock
8. [Concurrency](Concurrency): `All`, `Race` and fibers
9. [Retry and repeat](Retry-and-repeat): schedules and policies
10. [Failures](Failures): `Exit`, defects, interruption and suppressed failures
11. [Analyzers and diagnostics](Analyzers): MEFF001 to MEFF310
12. [Caveats](Caveats): limits and known issues
13. [Adopting in an application](Adopting-in-an-application): versions, boundaries, service lifetimes and tests

14. [Hosting](Hosting): background services, typed handlers, shutdown and diagnostic ownership (from `0.1.0-preview.3`)

## At a glance

| Type | Meaning |
|---|---|
| `Effect<T, E, R>` | Work that needs `R` and ends with `T` or `E` |
| `Scope<E, R>` | The handle a Gen block runs effects with |
| `Resource<T, E, R>` | A value that is released after use |
| `Exit<T, E>` | How a run ended: `Ok`, `Err`, `Die` or `Interrupted` |
| `Never` | A type with no values: an `Effect<T, Never, R>` cannot return an expected error; it can still die or be interrupted |
| `IHas<T>` | An environment that provides `T` |

`Result<T, E>`, `Ok<T>`, `Err<E>` and `Unit` come from [Moderato.Results](https://github.com/SingUp009/Moderato.Results).
