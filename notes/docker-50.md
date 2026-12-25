# docker

## Problem

Ran into an issue with docker where the order of operations mattered more than I thought.

## Investigation

Reproduced locally by simulating slow vue. The issue only appears under concurrent access - single-threaded tests pass fine. Classic race condition in the connection pool manager.

## Solution

Added validation at startup so it fails fast instead of silently.

## Lessons

- Always check for env var overrides when config seems to be ignored
- Add connection timeout logging, not just error logging
- Test under concurrent load, not just sequential

_2026-12-25_
