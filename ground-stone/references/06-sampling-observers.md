# Principle 6 — Sampling observers

## The rule

Some questions are answered best by watching from OUTSIDE the process, with
tools that never stop it. Probes (principles 1–5) answer "what value flowed
here"; sampling observers answer "where is the time going" and "where is it
stuck". Pick by question, and combine: sample to find the region, then probe
the region.

## Python: py-spy and friends

py-spy attaches to a running interpreter without halting it — exactly the
property pdb lacks, and the cure for the three classic "debugger doesn't work
in Python" cases (threads, multiprocessing, already-hung process).

- **Hang autopsy:** `py-spy dump --pid <pid>` prints every thread's current
  Python stack. A deadlocked or stuck pipeline confesses in one command. Use
  `--locals` for argument values if needed.
- **Where is the time going:** `py-spy top --pid <pid>` (live) or
  `py-spy record -o profile.svg -- python run.py` (flame graph). Includes
  native frames with `--native` when NumPy/SciPy time matters.
- **Multiprocessing:** add `--subprocesses` to follow worker pools — the case
  where pdb is most useless is the case py-spy handles natively.

Standard-library tripwires worth enabling for the whole investigation:

- `faulthandler.enable()` — native-crash tracebacks for free.
- `faulthandler.dump_traceback_later(timeout, exit=False)` — a watchdog that
  prints all stacks if the run exceeds its time budget: hang detection with
  zero external tooling, safe for CI.

## C++ on Windows: watch without attaching a debugger

- **ETW / Windows Performance Recorder + WPA:** system-wide sampling
  profiler. Answers "what is audiodg/the Editor doing during the glitch"
  without stopping either. CPU sampling, context switches, and audio-glitch
  analysis presets exist out of the box.
- **ProcDump:** the tripwire form. `procdump -e -ma <exe>` writes a full dump
  on first-chance exception; `-h` on hang; `-c 90 -s 5` on CPU spikes. The
  dump is then opened cold in WinDbg/VS — post-mortem instead of live
  attachment, so timing is never perturbed in vivo.
- **Process Explorer thread stacks:** the one-click `py-spy dump` equivalent
  for native processes.

## Choosing the tool

| Question | Tool |
|---|---|
| What value did stage X produce? | Probes + dumps (1–4) |
| Did X happen in the callback, how often? | RT counters (5) |
| Where is this hung process stuck? | py-spy dump / Process Explorer stacks |
| Where does the time go? | py-spy record / ETW sampling |
| Capture state AT the crash/hang, hands-off | faulthandler / ProcDump |

## Checklist

- [ ] Hangs answered with a stack dump before any probe is written
- [ ] Performance questions answered by sampling, not by timing printfs
- [ ] Multiprocess Python observed with `--subprocesses`, not guessed at
- [ ] Crash/hang tripwires (faulthandler / ProcDump) armed for intermittents
