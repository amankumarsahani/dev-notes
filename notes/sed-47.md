# sed

## What I got wrong

Was overcomplicating it. The simple approach is fine.

## What actually works

Read the source. The docs lag behind the implementation.

## The deeper issue

I think the real problem was my mental model. I was thinking about sed as a synchronous process, but it's fundamentally async. Once I adjusted my thinking, the API design made much more sense and the bugs disappeared.

_2026-12-21_
