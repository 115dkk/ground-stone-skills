# Principle 4 — State dumps

## The rule

Breadcrumbs answer WHERE; dumps answer WHAT. Once bisection has cornered one
stage, stop printing scalars and dump the full intermediate state to files at
the stage boundary — then compare states, not log lines.

## How

1. **Dump at boundaries, named by stage and run:**

   Python (arrays/audio):

   ```python
   def gs_dump(stage, arr):
       if GS:
           np.save(f"gs_dump/{RUN_ID}_{stage}.npy", arr)
           gs("dump", stage, sha=hashlib.sha256(arr.tobytes()).hexdigest()[:12],
              shape=arr.shape, nonfinite=int(np.count_nonzero(~np.isfinite(arr))))
   ```

   C++ (buffers): write raw float blocks with a tiny header (stage, frame,
   count) from the NON-real-time side (see principle 5 for getting data out
   of a callback).

2. **Compare checksums first.** The `sha=` keys ride the probe stream, so
   principle 3's diff localises the first differing stage for free — without
   opening a single dump file. Open dumps only for that stage.
3. **Then compare content.** Load good vs bad dump of the divergent stage and
   find the first differing element:

   ```python
   a, b = np.load("good_conv.npy"), np.load("bad_conv.npy")
   i = np.argmax(a != b) if a.shape == b.shape else None
   print(i, a.flat[i], b.flat[i])
   ```

   For audio, also write the dumps as WAV and listen — ears localise glitch
   character (click vs truncation vs DC) faster than plots.

## Tripwires: make corruption announce itself

Combine dumping with first-occurrence tripwires so you capture state AT the
moment of corruption instead of downstream:

```python
bad = ~np.isfinite(x)
if bad.any():
    gs("trip", stage, first_bad=int(np.argmax(bad)))
    gs_dump(stage + "_at_trip", x)
```

The same idea in C++: check for NaN/denormal once per block, dump on first
hit, and (optionally) latch a flag so you dump only once.

## Size discipline

- Dump on trigger conditions (first tripwire hit, frame N, stage boundary of
  the suspect stage), never unconditionally per frame.
- Keep `gs_dump/` out of version control; it dies with the investigation
  (principle 7).

## Checklist

- [ ] Dumps named `<run>_<stage>` and announced in the probe stream with a
      checksum
- [ ] First divergent STAGE found by checksum diff before opening any file
- [ ] First divergent ELEMENT found by tooling, not scrolling
- [ ] Nonfinite tripwires installed in the suspect region
