# Coding standards

The factory reviewer reads this file first and blocks a change that breaks
it. CI enforces the checkable rules: red CI sends the change back to the
implementer, green CI starts the review.

## Changes

- One change does one thing. The diff shows only what the task asks for.
- No drive-by edits. Report a defect outside the task; do not fix it here.
- Prefer deleting code to adding it. New code is the last option.

## Tests

- New behavior gets a test that fails without the change.
- Never weaken, skip, or delete a test to make the run green.
- No test may pass while the behavior it checks is broken.

## Errors

- Handle an error where it occurs, or return it honestly to the caller.
- Never ignore an error path. Never panic on input you do not control.

## CI checks for this repository

- `cargo test --workspace --locked` on Rust 1.99.1 (the Dockerfile toolchain)

## Done

The change is done when CI is green, the tests prove the behavior, and the
diff is minimal.
