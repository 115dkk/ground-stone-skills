---
name: ground-stone
description: >
  Ground-stone debugging: disciplined print/log/trace investigation for
  situations where an interactive debugger is useless or harmful — heisenbugs,
  real-time audio/video callbacks, breakpoints that destroy timing, code
  running inside system services, multiprocess or multithreaded Python that
  pdb cannot follow, release-only or CI-only failures, intermittent glitches.
  Use whenever the user mentions printf debugging, caveman debugging, adding
  prints or logs to chase a bug, a bug that disappears under a debugger or
  with optimizations off, a hang or glitch that cannot be reproduced in an
  IDE, or states that a debugger cannot be attached. Also use proactively when
  you are about to scatter print statements through a codebase: this skill
  replaces scattering with a method.
---

# Ground-Stone Debugging

Stone tools, but polished. When the debugger lies or cannot attach, logging
is not a primitive fallback — it is THE professional tool, and there is a
right way to hold it. A caveman with a flaked stone scatters `print("here")`.
A caveman with a ground stone bisects, tags, diffs, dumps, and cleans up.

## Gate: confirm you are actually in stone-age territory

Before using this skill, check the honest question: **would a debugger work
here?** If the process can be stopped without destroying the phenomenon, and
the runtime supports it, use the debugger — it is faster. Enter ground-stone
mode only when at least one of these holds:

- Stopping changes the phenomenon (timing bugs, races, heisenbugs).
- Stopping is forbidden (real-time audio/video callbacks, code inside a
  system service such as a Windows APO in audiodg, watchdog-supervised
  processes).
- The debugger cannot follow the execution (Python multiprocessing/threads,
  subprocess trees, remote CI runners, release-only crashes).
- The failure is intermittent and must be caught in the wild, not staged.

State which condition applies in your first message of the investigation.
If none applies, say so and use a debugger instead.

## The seven principles

Each principle has a detail file. Read a file when its situation arises; do
not load all seven up front.

| # | Principle | One line | Read when |
|---|-----------|----------|-----------|
| 1 | Bisect, don't shotgun | Each run must halve the suspect region | Placing your first probe, or probes have stopped narrowing things |
| 2 | Structured probes | Unique tags + machine-readable key=value lines | Writing any probe statement |
| 3 | Golden-run diff | Capture a good run, diff the bad run against it | The pipeline is deterministic, or you have any known-good input |
| 4 | State dumps | Dump intermediate state to files; compare checksums | You know WHERE it diverges and need to know WHAT diverged |
| 5 | Real-time-safe observation | No printf/alloc/locks in the hot callback | The suspect code runs in a real-time or latency-critical path |
| 6 | Sampling observers | Watch from outside without stopping (py-spy, ETW, ProcDump) | Hangs, "where is the time going", Python where pdb is useless |
| 7 | Probe hygiene | Every probe behind one toggle; remove or promote at the end | Starting the investigation (set up the toggle) and ending it |

Files: `references/01-bisect-probing.md` … `references/07-probe-hygiene.md`.

## Standard loop

1. **Gate.** Confirm stone-age conditions (above). Pick the reproduction
   command and the success/failure signal.
2. **Toggle first.** Before the first probe, set up the kill switch from
   principle 7 (env var or compile-time flag). All probes live behind it.
3. **Instrument.** Place probes per principles 1–2 (bisect placement,
   structured format). In real-time paths, use principle 5 primitives
   instead of printf.
4. **Run and narrow.** Reproduce, read the probe stream, halve the suspect
   region, move probes, repeat. If a golden run exists, apply principle 3
   diffing instead of eyeballing.
5. **Zoom to state.** When the region is one stage or function, switch from
   breadcrumbs to principle 4 state dumps and find the first divergent
   value/sample.
6. **Conclude.** State root cause with the evidence chain (which probe pair
   brackets it, which dump shows the divergence).
7. **Clean.** Principle 7 exit protocol: every probe is deleted or promoted
   (to a permanent debug-level trace, an assertion, or a regression test).
   `grep` for the tag prefix to prove zero leakage.

## Definition of done

- Root cause stated with probe/dump evidence, not narrative confidence.
- The repro now fails loudly (assertion or test) rather than mysteriously,
  OR the fix carries a regression test derived from the golden run.
- Tag-prefix grep across the diff returns nothing (or only intentionally
  promoted, toggled, rationale-commented trace points).

## Relationship to other skills

This skill supplies the instrumentation discipline inside any broader
diagnose/reproduce/minimise workflow. If a diagnosis-loop skill is active,
follow its phases and use ground-stone for every observation step.
