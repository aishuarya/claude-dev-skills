---
name: java-correctness
description: Prevent common Java bugs. Use when writing or reviewing Java logic, especially nulls, collections, money, time, concurrency, resources or exceptions.
---

# Java correctness

Style rules do not catch these. Check each one that applies.

## Values
- Compare objects with `equals`, not `==`. Override `hashCode` with `equals`.
- Do not mutate fields used in `hashCode` while the object is in a set or map.
- Money: `BigDecimal` built from strings, with an explicit rounding mode. Compare with `compareTo`.
- Watch integer overflow and division; use `Math.addExact` and friends where it matters.
- Time: `java.time` only. Store `Instant`; pass a `Clock` in so tests control it.
- Name the charset and locale: `StandardCharsets.UTF_8`, `Locale.ROOT`.

## Nulls and collections
- Return empty collections, not null. Use `Optional` for return values only.
- Return copies or unmodifiable views of internal collections.
- `Collectors.toMap` throws on duplicate keys; decide how to merge.
- Do not modify a collection while iterating it.

## Exceptions and resources
- Use try-with-resources for anything closeable, including `Files.lines`.
- Keep the cause when wrapping. Do not log and rethrow the same error.
- On `InterruptedException`, restore the flag with `Thread.currentThread().interrupt()`.
- Set timeouts on every network and database call.

## Concurrency
- Spring singletons hold no mutable request state.
- Use `computeIfAbsent` or `merge`, not check-then-put.
- Bound thread pools and queues. Handle the failure of every future.
