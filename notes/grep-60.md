# grep

Learned something useful about grep today.

## Key takeaway

The documentation is misleading on this point. Source code tells the real story.

## Details

I spent a while debugging this. The root cause was that grep caches aggressively by default, and when your tcp configuration changes, the stale cache causes confusing behavior. Adding a cache-busting parameter fixed it.

## See also

- tcp
- debugging

---
_2026-12-19_
