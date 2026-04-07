# Project Guidelines

## Architecture
- `oss.c` is the master simulator process. It owns shared memory setup/cleanup, advances the simulated clock, manages the 20-entry PCB table, forks workers, and reaps children.
- `worker.c` is a child process. It attaches to the shared clock in shared memory, computes its termination timestamp, then busy-waits until simulated time reaches that point.
- Shared memory contract is `struct CustomClock { int seconds; int nanoseconds; }` in both files. Keep both definitions in sync.

## Build And Run
- Build: `make`
- Clean: `make clean`
- Run: `./oss -n <total_processes> -s <max_simultaneous> -t <worker_lifetime_seconds> -i <launch_interval_seconds>`
- Quick help: `./oss -h`
- There is no automated test suite in this repo. Validate by building and running a short scenario.

## Conventions
- Preserve SysV shared memory lifecycle: create/attach in `oss.c`, attach/detach in `worker.c`, and always remove the segment on normal and signal-based exits.
- Keep nanosecond math normalized everywhere: when nanoseconds exceed `1000000000`, carry into seconds; when subtracting and nanoseconds go negative, borrow from seconds.
- Keep scheduling logic explicit and integer-based: compare `(seconds, nanoseconds)` pairs directly instead of using floating-point comparisons for runtime checks.
- Worker loop must remain a busy wait (`NO SLEEP`) per assignment constraints.
- Process table size is fixed at 20 entries. Preserve `occupied` flag semantics and slot reuse behavior.
- Console output format is assignment-sensitive. Avoid changing existing report prefixes/field order unless specifically requested.

## Project Gotchas
- This code uses SysV IPC (`ftok`, `shmget`, `shmat`, `shmctl`) and should be treated as Linux-first (WSL/Codespaces for Windows users).
- Both `oss.c` and `worker.c` currently call `ftok("makefile", 1337)`. Keep the path consistent across both files when making IPC-key related changes.

## References
- High-level usage notes and run example: [README.md](../README.md)
- Assignment spec and grading expectations: [docs/cs4760Assignment2Spring2026.pdf](../docs/cs4760Assignment2Spring2026.pdf)
