# Principle 3 — Golden-run diff

## The rule

Do not read logs; compare them. Capture the probe stream of a known-good run
(the *golden run*), reproduce the failure with identical probes, normalise
both, and diff. The first divergence is the crime scene.

## Why

Human eyes scanning a 5,000-line log miss the one changed digit. `diff`
does not. This converts "stare at output" into "binary search performed by
a tool", and it composes with principle 1: the first divergent probe tag IS
the new suspect midpoint.

## How

1. **Produce the golden stream.** Same build, same probes, an input known to
   succeed (or the last good commit, or the same input on the reference
   implementation):
   `GS_PROBES=1 ./run good_input 2> golden.log`
2. **Produce the bad stream** the same way: `2> bad.log`.
3. **Normalise volatile fields** (this is why principle 2 isolates them):

   ```bash
   norm() { sed -E 's/ t=[0-9.]+//; s/ tid=[0-9]+//; s/0x[0-9a-f]+/PTR/g' "$1"; }
   diff <(norm golden.log) <(norm bad.log) | head -40
   ```

4. **Read only the first divergence.** Everything after it is downstream
   wreckage; resist the urge to interpret it.
5. **Tighten and repeat.** Add probes around the first divergence, recapture
   both runs, diff again. The divergence point walks toward the root cause.

## Handling nondeterminism

- First, diff two GOOD runs against each other. Whatever differs there is
  inherent noise; extend the normaliser until two good runs diff clean.
  Only then compare good vs bad. (Skipping this step is the classic way to
  chase ghosts.)
- If ordering jitters (threads), sort sections by tag before diffing, or
  diff per-tag extracts: `grep GS-c4 golden.log | norm` vs same for bad.

## Where this shines

Deterministic pipelines — DSP, parsers, file transforms. A repository that
pins outputs with md5/`np.array_equal` baselines is already running
institutionalised golden-run diffs in CI; this principle is the live-debugging
form of the same idea, and a divergence you find here is a strong candidate
to become a permanent parity test (principle 7's promotion path).

## Checklist

- [ ] Golden and bad runs captured with identical probe sets
- [ ] Normaliser proven by diffing two good runs clean
- [ ] Only the FIRST divergence acted on
- [ ] Divergence candidates promoted to regression tests when confirmed
