# Principle 1 — Bisect, don't shotgun

## The rule

Every run must cut the suspect region roughly in half. If a probe placement
cannot, by its output, eliminate half of the remaining candidates, it is the
wrong placement.

## Why the flaked version fails

Shotgunning — sprinkling probes everywhere you are curious — produces a wall
of output whose reading time grows linearly with probes, while the
information gained grows much slower. Worse, it anchors you: you start
debugging the places you probed instead of the places the evidence points.
With bisection, N pipeline stages need ~log2(N) runs. A 16-stage pipeline is
4 runs, not 16.

## How

1. **Model the path as a line.** Input → stage A → B → C → … → output.
   Data-flow order, not file order.
2. **Probe the midpoint with an invariant, not curiosity.** A good midpoint
   probe checks something that MUST hold if everything upstream is correct:
   a count, a checksum, a finite-values check, a sorted-order check.
   "Is the data still sane here? yes/no" beats "what does it look like here".
3. **Run. Keep the suspect interval explicitly.** Write it down in your
   working notes each run: `suspect = (stage D, stage H]`. This prevents
   re-probing cleared territory.
4. **Move the probe to the new midpoint. Repeat** until the interval is one
   function or one loop. Then switch to state dumps (principle 4).

## Variants of the same search

- **Bisect the data**, not just the code: if a 14-speaker batch fails, run 7,
  then 3–4, until one item reproduces it. Smallest failing input first —
  every later run gets cheaper.
- **Bisect time** with `git bisect run <repro-script>` when the question is
  "which commit broke it". The repro script must exit 0/1 cleanly; your
  probes from principle 2 can power that script.
- **Bisect configuration**: half the config file commented out, then half of
  the failing half. Works on EqualizerAPO-style text configs directly.

## Pitfalls

- Multiple simultaneous bugs break clean bisection. If results contradict
  (the interval refuses to shrink), suspect two causes; split the symptom
  first, then bisect each.
- Nondeterministic failures need N repetitions per probe placement before
  declaring a half "clean". Decide N up front (e.g., 10 clean runs = clean).
- Do not bisect with probes that themselves perturb timing in real-time
  paths — use principle 5 primitives as the probe.

## Checklist

- [ ] Suspect interval written down and shrinking every run
- [ ] Each probe states an invariant with a yes/no answer
- [ ] Failing input minimised before deep probing
- [ ] Contradictory shrinkage treated as "more than one bug"
