# Review gates

Every change to this project passes through one review before it merges, whether the
author is a person or a delegated agent. The gate answers "should this land?"
before the correctness review. Reviews state one of four verdicts.

## Before reading code

Ask, in order:

1. Is the change needed? Name the issue, the failure it fixes, or the measured
   hotspot it addresses. A change without a source that asked for it does not
   proceed to review.
2. Does it add weight? New dependencies, new configuration surface, new
   environment variables, or new branches in existing code each need a stated
   reason. Configuration surface that no operator can discover is bloat.
3. Is it the smallest change that works? A targeted fix beats a refactor that
   happens to fix it. If the diff touches packages outside the stated scope,
   say why each one is affected.
4. Does something overlapping already exist? Search open changes first. Two
   competing implementations of one behavior get merged as one, not kept as
   two.

A change that fails any of these questions gets PARK or DECLINE regardless of
how good the code looks. Good code for the wrong change is still the wrong
change.

## Automated checks

Run the repository's `build.cmd check` or `bash build.sh check` before approval.
The shared gate requires vet, compilation, golangci-lint 2.12.2, race tests,
and the repository's convention checks. CI also requires clean Go formatting.
The common lint set checks unchecked errors, invalid error comparisons,
unclosed HTTP responses, missing contexts, unchecked SQL row errors,
ineffectual assignments, static analysis and unused code. Each repository
also has checks specific to its architecture.

Findings are reported without count limits. Existing debt may be recorded
using narrow exclusions that identify the file, linter and source statement.
Every new finding must be resolved. Remove exclusions as the debt is fixed.
When an exception is necessary for ongoing behavior, document its reason
where it is configured.

## Verdicts

- **APPROVE** — passes the gate and correctness review. Performance and
  resource claims carry measured before/after numbers from the same input.
- **REQUEST-CHANGES** — the change is wanted; specific fixes are listed. The
  author re-pushes; the reviewer re-reads the new head, not the old one.
- **PARK** — potentially useful, but missing evidence, superseded by an active
  change, or stale with no response. Record what is missing so the change can
  reopen cleanly later. PARK is not a slow DECLINE.
- **DECLINE** — fails the gate: duplicate of a better change, unrequested
  complexity, or a non-goal. Close it; do not leave it open forever.

## Evidence rules

- Verify against the exact head being reviewed. Line numbers and file states
  come from that revision, never from memory or an earlier pass.
- Performance, memory and concurrency claims require measurements: the command,
  the input, the numbers. "Feels faster" and "should reduce allocations" are
  not evidence.
- Concurrency changes run under `-race`. A green race run on the affected
  packages is part of APPROVE, not a formality.
- State honestly which checks were run. A reviewer who did not build the
  change says so; an unchecked box claiming a test passed is worse than an
  empty one.
- Read existing review comments before posting. Repeating a raised point wastes
  both sides; confirming a fixed point saves the author a round.

## Keeping history clean

One focused change per review keeps `git log` bisectable. Unrelated fixes found
along the way become their own change, mentioned in the description, not extra
commits inside this one. When several changes touch the same area, review them
together for consistency but merge in a stated order so each step builds.

On regression: revert first, then investigate. A confirmed crash, data-loss or
performance regression lands as a clean revert while the cause is studied, not
as a band-aid stacked on top of the broken commit.

## Project verification

See [conventions](conventions.md) for the architecture rules and project-specific checks.
