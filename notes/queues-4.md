# queues - links

## Resources

- [queues reference](https://overreacted.io/queues) - Good overview

## Notes

Covers edge cases I hadn't considered.

_2026-04-03_


## Update (2026-12-06)

Clarified a few points that were vague. Specifically, the initialization order matters: configure logging first, then connections, then start the worker pool. Doing it out of order causes silent failures.

_2026-12-06_
