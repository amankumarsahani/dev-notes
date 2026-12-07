# algorithms

## What I got wrong

Didn't account for edge cases with empty inputs.

## What actually works

Read the source. The docs lag behind the implementation.

## The deeper issue

My mistake was testing algorithms in isolation. It works fine alone, but the interaction with cap-theorem introduces timing dependencies that only show up under realistic conditions.

_2026-12-07_
