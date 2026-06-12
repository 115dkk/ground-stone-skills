# ground-stone

> 🇰🇷 한국어 버전: [README.ko.md](README.ko.md)

A debugging skill for [Claude Code](https://docs.claude.com/en/docs/claude-code) agents (and any
agent runtime that reads `SKILL.md` files): **disciplined print/log/trace
investigation for the places where a debugger is useless or harmful.**

## The name

"Caveman debugging" is the old insult for printf debugging — stone-age
tooling. But the insult misses something: in some territories the stone is
the only tool that works. You cannot set a breakpoint inside a real-time
audio callback; the act of stopping destroys the timing you are trying to
observe. You cannot meaningfully attach pdb to a Python multiprocessing pool.
Heisenbugs vanish the moment a debugger slows the process down.

In those territories the question is not *stone or steel*. It is
*flaked stone or ground stone* — Paleolithic or Neolithic. A caveman with a
flaked stone scatters `print("here")` everywhere and squints at the wall of
output. A caveman with a **ground stone** bisects, tags, diffs, dumps, and
cleans up after the kill.

This skill teaches the agent to grind the stone.

## When it applies

The skill opens with a gate: *if a debugger would work, use the debugger.*
It activates only when at least one of these holds:

- Stopping changes the phenomenon (timing bugs, races, heisenbugs)
- Stopping is forbidden (real-time audio/video callbacks, code inside system
  services, watchdog-supervised processes)
- The debugger cannot follow (Python multiprocessing/threads, subprocess
  trees, remote CI runners, release-only crashes)
- The failure is intermittent and must be caught in the wild

## The seven principles

| # | Principle | One line |
|---|-----------|----------|
| 1 | [Bisect, don't shotgun](references/01-bisect-probing.md) | Every run must halve the suspect region |
| 2 | [Structured probes](references/02-structured-probes.md) | Unique tags + machine-readable `key=value` lines — never a bare "here" |
| 3 | [Golden-run diff](references/03-golden-run-diff.md) | Don't read logs; capture a good run and `diff` the bad one against it |
| 4 | [State dumps](references/04-state-dumps.md) | Breadcrumbs say *where*; dumped buffers and checksums say *what* |
| 5 | [Real-time-safe observation](references/05-realtime-safe-observation.md) | In the hot callback, printf IS the bug — atomics and lock-free rings instead |
| 6 | [Sampling observers](references/06-sampling-observers.md) | Watch from outside without stopping: py-spy, ETW, ProcDump, faulthandler |
| 7 | [Probe hygiene](references/07-probe-hygiene.md) | Kill switch before the first probe; every probe deleted or promoted at the end |

The main `SKILL.md` carries the gate, the workflow loop, and the definition
of done. The seven reference files are loaded by the agent only when the
matching situation arises (progressive disclosure), so the skill stays cheap
in context until a principle is actually needed.

A few load-bearing ideas, in human terms:

- **Observation must cost less than the timing slack of the path it
  observes** — otherwise the act of looking changes what you see. That single
  sentence is why principle 5 exists and why the skill verifies the observer
  against an unobserved run.
- **A probe stream you can only read is a flaked stone; a probe stream you
  can compute on is a ground one.** Unique tags and `key=value` formatting
  turn debugging output into data, which is what makes golden-run diffing
  possible.
- **A debugging session should leave the codebase safer than it found it.**
  The exit protocol gives every probe exactly three fates — delete, promote
  to a permanent trace point, or promote to an assertion/regression test.
  "Forgotten in a commit" is not one of them, and the probes' unique tag
  prefix doubles as the leak detector: `git diff | grep "GS-"`.

## Layout

```
ground-stone/
├── SKILL.md                              # gate + workflow + the seven-principle index
└── references/                           # one file per principle, loaded on demand
    ├── 01-bisect-probing.md
    ├── 02-structured-probes.md
    ├── 03-golden-run-diff.md
    ├── 04-state-dumps.md
    ├── 05-realtime-safe-observation.md
    ├── 06-sampling-observers.md
    └── 07-probe-hygiene.md
```

## Install

Clone or download, then copy the `ground-stone` folder into your skills
directory:

```bash
# per-project
cp -r ground-stone <your-repo>/.claude/skills/

# or per-user
cp -r ground-stone ~/.claude/skills/
```

No dependencies. The optional tools mentioned by principle 6 (py-spy,
ProcDump, Windows Performance Recorder) are suggested to the agent when
relevant, not required.

## Usage

The skill triggers from its description whenever the conversation involves
printf/caveman debugging, a bug that disappears under a debugger, a hang that
can't be reproduced in an IDE, or real-time code that can't be paused. You
can also invoke it explicitly: *"use ground-stone on this"*.

It composes with diagnosis-loop skills (reproduce → minimise → fix): those
own the phases, ground-stone owns the instrumentation discipline inside every
observation step.

## Provenance

Forged while maintaining two audio projects — a Python HRIR processor and a
C++ Windows APO whose hot path runs inside the system audio service. The
formative bug: a reverb tail that truncated around 1000 ms, blamed for years
on "how Windows real-time audio is." It wasn't. It was a boolean latch nobody
had probed — found, once instrumented properly, in under two hours. This
skill is that lesson, written down.

## License

[MIT](LICENSE)
