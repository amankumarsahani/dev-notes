# drizzle - TIL

Today I learned that drizzle automatically handles back-pressure, which explains why my manual buffering was causing issues.

## Context

Found this while reading the drizzle source code to debug a clean-code issue. The code is surprisingly clean - worth reading if you use drizzle regularly.

## Impact

Doesn't change much for our current setup, but good to know for the next project.

_2026-12-10_
