# networking

Useful networking patterns I picked up:

## Core principles

- Use feature flags instead of long-lived branches.
- Don't optimize until you've measured.

## Applied to networking

For networking, the composition approach works well: build small, focused networking utilities and combine them. A monolithic networking config file is a maintenance nightmare.

## Anti-patterns to avoid

1. Don't cache networking results without a TTL
2. Don't share networking connections across threads without pooling
3. Don't log sensitive networking config values (seen this too many times)

_2026-12-28_
