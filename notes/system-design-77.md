# system-design

Useful system-design patterns I picked up:

## Core principles

- Logging > debugging in production.
- Make illegal states unrepresentable.

## Applied to system-design

With system-design, the boundary validation principle is especially important because invalid inputs can cascade through the entire pipeline before failing with a cryptic error three layers deep.

## Anti-patterns to avoid

1. Don't cache system-design results without a TTL
2. Don't share system-design connections across threads without pooling
3. Don't log sensitive system-design config values (seen this too many times)

_2026-12-16_
