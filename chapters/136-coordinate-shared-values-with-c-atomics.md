# 136 - Coordinate Shared Values with C Atomics

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 061 - Store and Use an Address with a Pointer, 129 - Use C Type Qualifiers Correctly

**Core idea:** C atomics provide operations that can safely coordinate access to atomic objects between threads. `volatile` is not a substitute for atomic operations, and atomics do not make unrelated shared data safe automatically.

| [Previous: Store Variable-Length Data in a Flexible Array Member](135-store-variable-length-data-in-a-flexible-array-member.md) | [All chapters](../README.md) | [Next: Handle Signals and Non-local Jumps Carefully](137-handle-signals-and-non-local-jumps-carefully.md) |
| --- | :---: | --- |

## Why ordinary shared writes are unsafe

If two threads access the same non-atomic object concurrently and at least one access modifies it without synchronization, the program has a data race. In C, a data race is undefined behavior.

An atomic object provides operations that are indivisible with respect to other atomic operations on that object.

```c
#include <stdatomic.h>

static atomic_uint completed_jobs = 0;

void mark_job_complete(void)
{
    atomic_fetch_add_explicit(&completed_jobs, 1, memory_order_relaxed);
}

unsigned int completed_job_count(void)
{
    return atomic_load_explicit(&completed_jobs, memory_order_relaxed);
}
```

This counter is appropriate when the number itself is the only shared information and it does not publish access to other data. `memory_order_relaxed` guarantees atomicity and a single modification order for this object, but does not impose ordering on unrelated memory.

## Memory ordering at a high level

- `memory_order_relaxed` provides atomicity without synchronization ordering for other objects.
- Acquire and release operations can establish a happens-before relationship when used correctly on a shared atomic.
- Sequential consistency provides a single total order for sequentially consistent atomic operations, often the easiest model to start with.

Choose ordering based on the relationship the program needs. Incorrectly weakening memory order can create subtle bugs. Use mutexes when they make the design clearer.

## Atomics are not necessarily lock-free

An atomic type may use an implementation-provided lock. Atomics still have the language's correctness guarantees, but do not assume every atomic operation is lock-free. The optional `<threads.h>` library may also be unavailable on some C implementations.

## Solved review questions

1. **Does `volatile int` prevent a data race?** No. Use an atomic type or a synchronization primitive such as a mutex.
2. **What does relaxed ordering guarantee for one atomic counter?** Atomic updates and a consistent modification order for that counter, without synchronization ordering for unrelated data.

## Solved exercises

1. **Increment a shared event count.** Declare `static atomic_uint events = 0;` and call `atomic_fetch_add_explicit(&events, 1, memory_order_relaxed);`.
2. **Publish a completed result to another thread.** Use a release store after writing the result and an acquire load before reading it, or protect both operations with a mutex. Ensure the reader observes the matching flag value.

## Solved coding challenge: atomic request counter

```c
#include <stdatomic.h>

static atomic_uint requests = 0;

void record_request(void)
{
    atomic_fetch_add_explicit(&requests, 1, memory_order_relaxed);
}

unsigned int request_total(void)
{
    return atomic_load_explicit(&requests, memory_order_relaxed);
}
```

Each call increments the counter atomically. If only the total is shared, relaxed order is sufficient. This code demonstrates atomic operations; it does not itself create threads. Compile in C11 or later mode, and verify that the chosen compiler supports `<stdatomic.h>`.

## References

- [C atomic operations](https://en.cppreference.com/w/c/atomic)
