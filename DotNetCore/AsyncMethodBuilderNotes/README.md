Custom `AsyncMethodBuilder` implementations in .NET allow developers to hijack the C# compiler's `async`/`await` state machine transformation. Currently, C# restricts `[AsyncMethodBuilder]` to types with 0 or 1 generic type parameter (representing Task and Task<T>).
If C# were extended to support n-arity generic arguments (e.g., `MyTask<T1, T2, ...>`), it would unlock the ability to use `async`/`await` syntax as a general-purpose monadic comprehension (similar to Haskell's do-notation or Scala's for-comprehensions) rather than just a tool for asynchronous scheduling.

# 1. Standard Uses (Current 0- and 1-Arity Support)

Today, custom `AsyncMethodBuilder`s are primarily used to control allocation, scheduling, and execution semantics:
• Zero-Allocation Tasks (`ValueTask` / `PoolingAsyncValueTaskMethodBuilder`): Avoids heap allocations by pooling the underlying state machine boxes when an `async` method completes asynchronously.
• Custom Schedulers & Deterministic Concurrency: Used in game engines (like Unity's `UniTask`) or simulation frameworks to tie await continuations directly to a specific frame loop, main thread, or deterministic virtual clock without the overhead of SynchronizationContext.
• Stackless Coroutines & Generators: Building lightweight state machines that yield control cooperatively without relying on thread pools or OS threads.

# 2. Potential Uses with N-Arity Generic Support

Supporting `T1, T2, ... Tn` would allow the return type of an async method to encode multiple independent type channels (like errors, state, dependencies, or multiple outputs) that evolve or accumulate across await points.

## Typed Error Handling (`Result<TValue, TError>`)

Currently, `async` methods can only fail via untyped exceptions. With a 2-arity builder (`Result<T, E>`), you could `await` operations that return `Result<U, E>` and automatically short-circuit on the first error—functioning like Rust's `?` operator.
```csharp
// Hypothetical 2-arity AsyncMethodBuilder on Result<T, E>
public async Result<UserProfile, DbError> GetProfileAsync(int userId)
{
    // If GetUserAsync returns Err(DbError), the builder immediately halts 
    // and returns Result<UserProfile, DbError>.FromError(err) without throwing.
    User user = await GetUserAsync(userId); 
    Permissions perms = await GetPermissionsAsync(user.RoleId);
    return new UserProfile(user, perms);
}
```

## Asynchronous Dependency Injection (`ReaderTask<TEnv, TResult>`)

A 2-arity builder could act as a Reader monad, implicitly threading an environment or context (like a `CancellationToken`, database transaction, or tenant context) through every await call without passing it as an explicit parameter to every helper method.
```csharp
public async ReaderTask<RequestContext, Invoice> ProcessOrderAsync(int orderId)
{
    // 'await' automatically extracts RequestContext from the builder's state 
    // and passes it to sub-tasks.
    var order = await FetchOrderAsync(orderId); 
    return await GenerateInvoiceAsync(order);
}
```

## Stateful Workflows (`StateTask<TState, TResult>`)

A 2-arity builder can thread mutable or immutable state transitions through an asynchronous workflow without relying on AsyncLocal<T> (which incurs execution context copy overhead).
• Use case: Parsers, financial transaction pipelines, or step-by-step sagas where each await step inspects and transforms TState while producing intermediate results.

Multi-Outcome / Union Return Types (OneOf<T1, T2, T3>)

With 3 or more generic parameters, an async method could return discriminated unions natively. Different return paths or await short-circuits within the method body could resolve to different generic slots (T1, T2, or T3).
• Use case: HTTP handlers returning async OneOf<Ok<Data>, NotFound, ValidationError> where awaiting a validation step that fails automatically populates the ValidationError slot.

## Effect Systems & Capabilities (Effect<TResult, TEffects...>)

In advanced type-level programming, extra generic arguments can represent tracked side effects or required capabilities (e.g., IO, Network, Logging). The builder could enforce at compile-time that an async method only awaits sub-operations whose effects are a subset of the parent method's signature.

## Why C# Doesn't Have This Yet

The main hurdle isn't the builder itself, but type inference and `AwaitUnsafeOnCompleted` constraints:
1. Unconstrained Intermediate Types: In a method returning Result<T, E>, an intermediate await might return Result<OtherType, E>. The builder's AwaitOnCompleted<TAwaiter, TStateMachine> would need complex generic constraints to ensure E matches while allowing OtherType to vary.
2. Performance Philosophy: C# compiler features are heavily biased toward zero-overhead abstractions for systems programming. Generalizing async/await into a higher-kinded monadic syntax introduces boxing and delegate allocation challenges that conflict with .NET's low-level performance goals.
Would you like to explore how to work around this limitation today (e.g., using single-arity builders with AsyncLocal, source generators, or custom awaiters), or dive into the compiler lowering mechanics of AsyncMethodBuilder?
