# performance

```
# performance config / example
# -------------------------
# Keeping this here because I always forget the syntax

# Basic configuration
# setting_1 = "value"
# setting_2 = true
# setting_3 = 30  # seconds

# Advanced options (uncomment as needed)
# pool_size = 10
# timeout = 5000  # ms
# retry_count = 3
# retry_backoff = "exponential"

# Environment-specific overrides
# Use ENV vars: PERFORMANCE_SETTING_1, PERFORMANCE_SETTING_2
```

## Notes

- Default config is fine for development
- Tighten timeouts and pool sizes for production
- Environment variables take precedence over config file

_2026-09-21_

## Comparison with logging

| Aspect | This | logging |
|--------|------|-------|
| Performance | High | Medium |
| Setup complexity | Medium | Low |
| Maturity | Stable | Evolving |

_2026-12-05_

