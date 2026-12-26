# git

Learned something useful about git today.

## Key takeaway

Error handling here is subtle - silent failures can cause hard-to-debug issues downstream.

## Details

The issue shows up when you combine git with concurrency. Individually they work fine, but together the ordering matters. Specifically, you need to initialize git before setting up concurrency, otherwise the state gets corrupted silently.

## See also

- concurrency
- dns

---
_2026-12-09_

## Example

```
# Minimal reproduction of the issue
# Run with: [command here]
input = prepare_test_data()
output = process(input)
assert output.status == 'ok', f'Expected ok, got {output.status}'
```

_2026-12-26_
