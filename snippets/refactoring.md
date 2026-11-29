<!-- Last major revision: 2026-11-11 -->
# refactoring

Learned about refactoring today.

## Key takeaway

Error handling is subtle - silent failures cause issues downstream.

_2026-04-17_

## Update (2026-05-24)

Added some context from a recent project. We hit the exact issue described in the 'Gotchas' section. The fix was straightforward once we identified it, but finding the root cause took hours.

_2026-05-24_


## Example

```
# Quick example of the pattern described above
# Step 1: Initialize
resource = init(config)
# Step 2: Use
result = resource.process(data)
# Step 3: Cleanup
resource.close()
```

_2026-11-29_
