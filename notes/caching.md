# caching - bookmark

Reference for future use.

## Summary

Most edge cases can be handled with good abstractions. The key insight is that caching errors fall into two categories: retryable and terminal. Handle them differently.

## Key points

- caching and awk are often used together, but they solve different problems
- The ecosystem is mature - prefer well-maintained libraries over rolling your own
- Migration guides between major versions are usually incomplete - test thoroughly

Related: awk, ssl

_2026-11-06_

## FAQ

**Q: When should I use this vs the alternative?**

A: Use this when you need the specific guarantees it provides. For simpler cases, the alternative is fine.

## Example

```
# Minimal reproduction of the issue
# Run with: [command here]
input = prepare_test_data()
output = process(input)
assert output.status == 'ok', f'Expected ok, got {output.status}'
```

_2026-12-25_
