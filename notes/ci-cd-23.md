# ci-cd

## Problem

Ran into an issue with ci-cd where defaults changed between versions and broke things.

## Investigation

Checked the logs, nothing obvious. Enabled debug mode and found that ci-cd was retrying silently and eventually giving up. The retry backoff was exponential with no cap, so after a few failures it was waiting 5+ minutes between retries.

## Solution

Had to explicitly set the option - can't rely on defaults.

## Lessons

- Always check for env var overrides when config seems to be ignored
- Add connection timeout logging, not just error logging
- Test under concurrent load, not just sequential

_2026-07-05_


## Related

- **zod**: Complementary tool - often used alongside this

## Comparison with kubernetes

| Aspect | This | kubernetes |
|--------|------|----------|
| Performance | High | Medium |
| Learning curve | Steep | Gentle |
| Setup complexity | Medium | Low |

_2026-12-10_

## Comparison with nextjs

| Aspect | This | nextjs |
|--------|------|------|
| Setup complexity | Medium | Low |
| Learning curve | Steep | Gentle |
| Community | Large | Growing |

_2027-01-01_
