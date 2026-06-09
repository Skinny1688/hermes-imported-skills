---
name: debugging-code
description: "Interactively debug source code — set breakpoints, step through execution, inspect live variable state, evaluate expressions, and navigate the call stack to trace root causes. Use when a program crashes, produces wrong output, or print-statement debugging isn't revealing enough."
version: 1.0.0
author: Hermes Agent (adapted from AlmogBaku/debug-skill)
license: MIT
metadata:
  hermes:
    tags: [debugging, breakpoints, dap, interactive, stepping, call-stack, variables]
    related_skills: [systematic-debugging, test-driven-development]
---

# Interactive Debugger

Use when a program crashes, produces wrong output, or you need to understand exactly
how execution reached a particular state — and running it again with more print statements
won't give you the answer fast enough.

You can pause a running program at any point, read live variable values and the call stack
at that exact moment, step forward line by line or jump to the next breakpoint, and
evaluate arbitrary expressions against the live process — all without restarting.

## Setup

This skill uses `dap`, a CLI tool that runs a background daemon to interact with the debugger
via the DAP Protocol, maintaining the debugger state so you can simply interact with it
with multiple calls.

If `dap` isn't installed (check: `command -v dap`), install it:

From Homebrew (macOS):
```bash
brew install AlmogBaku/tap/dap
```

Installer script:
```bash
bash scripts/install-dap.sh
```

Install from sources:
```bash
go install github.com/AlmogBaku/debug-skill/cmd/dap@latest
```

Supports natively Python, Go, Node.js/TypeScript, Rust, C/C++, and any other language
that supports DAP.

If a debugger backend is missing or fails to start, see the debug-skill repository for
installation instructions for each supported backend.

For all commands and flags: `dap --help` or `dap <cmd> --help`.

## Starting a Session

`dap debug <file>` launches the program under the debugger. Backend is auto-detected
from the file extension.

Choose your starting strategy based on what you know:

- **Have a hypothesis** — set a breakpoint where you expect the bug: `dap debug script.py --break script.py:42`
- **Conditional breakpoint** — only stop when a condition is met: `dap debug script.py --break "script.py:42:x > 5"` (always quote specs with conditions)
- **Multi-file app** — breakpoints across modules: `--break src/api/routes.py:55 --break src/models/user.py:30`
- **No hypothesis, small program** — walk from entry: `dap debug script.py --stop-on-entry`
- **Exception, location unknown** — `dap debug script.py --break-on-exception raised` (Python) / `all` (Go/JS)
- **Remote process** — `dap debug --attach host:port --backend <name>`
- **Process already running** — `dap debug --pid <PID> --backend <name>`

**Session isolation:** `--session <name>` keeps concurrent agents from interfering.

## The Debugging Mindset

Reach for a debugger when reading source alone can't validate the root cause.
A debugger lets you *observe* what *does* happen: actual values, actual path, actual state.
When that diverges from what *should* happen, you've found your bug.

**Two strikes, rethink.** If two hypotheses fail at the same location, your mental model
is wrong. Re-read the code, form a *completely different* theory with different breakpoints.

**Escalate gradually.** Start with `dap eval` to test a quick hypothesis. Use conditional
breakpoints to filter noise. Fall back to full breakpoints + stepping only when you need
interactive control.

**Set breakpoints instead of prints.** When you feel the urge to print something,
set a breakpoint instead.

## Know Your State

Every `dap` execution command returns full context automatically: current location,
source, locals, call stack, and output. At each stop, ask:

- Do the local variables have the values I expected?
- Is the call stack showing the code path I expected?
- Does the output so far reveal anything unexpected?

**Trace causation up the stack.** If a value is wrong at frame 0, check
`dap eval "<expr>" --frame 1` to see what the caller passed. Keep going up until you
find the frame where the value first became wrong — that's the origin of the bug.

## Setting Breakpoints Strategically

- Set where the problem *begins*, not where it *manifests*
- Exception at line 80? Root cause is upstream — start earlier
- Uncertain? Bisect: `--break f:20 --break f:60` — halves the search space

**Where to break:**

- **Boundaries** — where data crosses a format, representation, or module boundary
- **State transitions** — the line that assigns or mutates the corrupted value
- **Wrong branch** — the condition whose inputs led to the bad path
- **Antipatterns** — don't break inside library code; break at the call site instead

### Managing Breakpoints Mid-Session

```bash
dap continue --break app.py:50              # add breakpoint deeper, then continue
dap continue --remove-break app.py:20       # drop a breakpoint you're done with
dap break add app.py:42 app.py:60           # add multiple breakpoints at once
dap break list                              # see what's set
dap break clear                             # start fresh
```

### Conditional Breakpoints

Stop only when a condition is true — essential for loops, hot paths, and specific
input values.

```bash
dap debug app.py --break "app.py:42:i == 100"            # skip 99 iterations
dap debug app.py --break "app.py:30:user_id == 123"      # reproduce user-specific bug
dap continue --break "app.py:50:len(items) == 0"         # catch the empty-list case
```

### Invariant Breakpoints

Conditional breakpoints as runtime assertions — stop the *moment* something goes wrong:

```bash
dap debug app.py --break "bank.py:68:balance < 0"          # catch the overdraft
dap debug app.py --break "pipe.py:30:type(val) != int"     # type violation
```

## Navigating Execution

```bash
dap step                         # step over
dap step in                      # step into
dap step out                     # step out
dap continue                     # jump to next breakpoint
dap continue --to file:line      # run to line (temp breakpoint, auto-removed)
dap context                      # re-inspect current state without stepping
dap output                       # drain buffered stdout/stderr
dap inspect <var> --depth N      # expand nested/complex objects
dap pause                        # interrupt a running/hanging program
dap restart                      # restart with same args and breakpoints
dap threads                      # list all threads
dap thread <id>                  # switch thread context
```

Use `dap eval "<expr>"` to probe live state without stepping:

```bash
dap eval "len(items)"
dap eval "user.profile.settings"
dap eval "expected == actual"       # test hypothesis on live state
dap eval "self.config" --frame 1    # frame 1 = caller
```

## Walkthrough

**Bug: `compute()` returns `None`**

```
Hypothesis: result not assigned before return
→ dap debug script.py --break script.py:41
  Locals: result=None, items=[]   ← wrong, and input is also empty

New hypothesis: caller passing empty list
→ dap eval "items" --frame 1      → []   ← confirmed
→ dap step out                    → caller at line 10, no guard for empty input
→ dap continue --break script.py:8 --remove-break script.py:41
  Stopped at main():8, items loaded from config as []

Root cause: missing guard. Fix → dap stop.
```

## Verify Your Fix

While paused at the bug, use `eval` to test your proposed fix expression against
the live state. Then edit and `dap restart` to confirm end-to-end.

After applying a fix, re-run the same scenario to verify. `dap restart` re-runs with
the same args and breakpoints — a fast feedback loop.

## Cleanup

The `dap` session is usually automatically terminated when the program exits or after
an idle timeout. When not closed properly, terminate manually: `dap stop`.