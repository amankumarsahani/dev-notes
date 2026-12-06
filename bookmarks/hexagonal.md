# hexagonal

## Details

The trick is to separate the read and write paths. Streaming is more resilient to timeouts.

## See also

- concurrency
- graphql

_2026-01-15_

## FAQ

**Q: How does this scale?**

A: Tested up to ~10k concurrent connections. Beyond that, you need to shard or use a different approach.
