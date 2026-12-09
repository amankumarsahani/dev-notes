# dns - TIL

Today I learned that dns supports streaming out of the box - no need for the workaround I was using.

## Context

Found this while reading the dns source code to debug a tmux issue. The code is surprisingly clean - worth reading if you use dns regularly.

## Impact

Reduces our dns boilerplate by ~40%. Going to refactor the existing handlers this week.

_2026-12-09_
