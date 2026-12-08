<!-- Last major revision: 2026-10-28 -->
# typescript

## Details

The issue shows up when you combine typescript with websockets. Need to initialize typescript first.

## See also

- websockets
- kubernetes

_2026-02-23_

See also: react

See also: rest-api




## Update (2026-06-30)

Revisited this - the approach still holds up. Added some benchmarks: latency dropped from ~200ms to ~50ms after applying the batching strategy described above.

_2026-06-30_


## Update (2026-09-09)

Revisited this - the approach still holds up. Added some benchmarks: latency dropped from ~200ms to ~50ms after applying the batching strategy described above.

_2026-09-09_

## FAQ

**Q: When should I use this vs the alternative?**

A: Tested up to ~10k concurrent connections. Beyond that, you need to shard or use a different approach.
