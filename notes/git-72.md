# git

## What I got wrong

Mixed up the sync and async variants.

## What actually works

Read the source. The docs lag behind the implementation.

## The deeper issue

The root cause was premature abstraction. I built a generic git wrapper before I understood the use cases. Ended up ripping it out and using git directly - less code, fewer bugs, easier to reason about.

_2026-12-30_

