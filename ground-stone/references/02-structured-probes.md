# Principle 2 — Structured probes

## The rule

Every probe line is unique, greppable, and machine-readable. No probe ever
says only "here".

## Format

```
[GS-<id>] <site> <key>=<value> <key>=<value> ...
```

- **`GS-<id>`**: a short unique tag per probe (`GS-a1`, `GS-a2`…). The
  prefix `GS-` is the investigation-wide marker; it powers cleanup
  (principle 7) and extraction. One prefix per investigation.
- **`<site>`**: function or stage name. Stable across runs.
- **`key=value` pairs**: the payload. Numbers carry units in the key
  (`peak_db=-3.1`, `frames=1024`). Booleans as 0/1.

Python:

```python
import os, sys
GS = os.environ.get("GS_PROBES") == "1"

def gs(tag, site, **kv):
    if GS:
        pairs = " ".join(f"{k}={v}" for k, v in kv.items())
        print(f"[GS-{tag}] {site} {pairs}", file=sys.stderr, flush=True)
```

C++ (non-real-time paths only — see principle 5 otherwise):

```cpp
#if GS_PROBES
#define GS(tag, fmt, ...) fwprintf(stderr, L"[GS-" tag L"] " fmt L"\n", __VA_ARGS__)
#else
#define GS(tag, fmt, ...) ((void)0)
#endif
```

## Rules that make the stream usable

1. **One event, one line.** Multi-line dumps go to files (principle 4), never
   into the probe stream — they wreck diffing and grepping.
2. **Separate stable from volatile.** Timestamps, pointers, PIDs, and thread
   ids are volatile; put them at the END of the line or in dedicated keys
   (`t=`, `tid=`) so principle-3 normalisation can strip them with one regex.
   Never interleave volatile values inside stable keys.
3. **stderr, flushed.** Crashes eat buffered stdout. `flush=True` in Python;
   stderr is unbuffered in C. If the process dies, the last line you see is
   then trustworthy.
4. **Counters over prose.** `frame=1024 dropped=3` survives analysis;
   "dropped a few frames around 1s" does not.
5. **Identity of the data, not the container.** Log lengths, checksums,
   first/last elements, min/max — not `<object at 0x7f…>`.

## Why machine-readable

The stream becomes input for tools instead of for eyes: `grep GS-a3 | wc -l`
counts events, `awk` extracts a column into a plot, and principle 3 can diff
two runs mechanically. A probe stream you can only read is a flaked stone; a
probe stream you can compute on is a ground one.

## Checklist

- [ ] Every probe has a unique `GS-` tag
- [ ] key=value only; units in key names
- [ ] Volatile fields isolated (strippable by one regex)
- [ ] stderr + flush
- [ ] No multi-line payloads in the stream
