# Principle 7 — Probe hygiene

## The rule

Set up the kill switch BEFORE the first probe; at the end, every probe is
deleted or promoted — never merely forgotten. The classic caveman crime is
not using prints; it is shipping them.

## The toggle (set up first, not last)

One switch controls every probe in the investigation:

- **Python:** `GS = os.environ.get("GS_PROBES") == "1"` in one helper module;
  every probe and dump goes through it. Off = zero output, near-zero cost.
- **C++:** a single `GS_PROBES` compile definition guarding the `GS(...)`
  macro and the ring-buffer drain thread. Off = the probes do not exist in
  the binary; `if constexpr` variants keep them type-checked but emitted
  nowhere.

The unique `GS-` tag prefix (principle 2) doubles as the leak detector:

```bash
git diff origin/master... | grep -n "GS-" && echo "probes leaked"
```

Run this before opening the PR. A pre-commit hook or CI grep for the prefix
makes the protection structural instead of disciplinary.

## Exit protocol (end of investigation)

Walk every probe — `grep -rn "GS-" --include='*.py' --include='*.cpp' .` —
and give each one of exactly three fates:

1. **Delete.** The default. The probe answered a one-time question.
2. **Promote to a permanent trace point.** It earned its keep (it would
   shorten the NEXT investigation). Rewrite it as a proper debug-level log
   with a rationale comment, behind the project's normal logging config —
   not behind the investigation toggle.
3. **Promote to an assertion or test.** The strongest fate. A tripwire that
   caught corruption becomes an assert; a golden-run divergence (principle 3)
   becomes a pinned regression test. This is how a debugging session leaves
   the codebase safer than it found it, and it is the same promotion path
   the repository's parity-test culture institutionalises.

Then delete `gs_dump/`, and record in the issue/PR: root cause, the evidence
chain, and — if the probes were deleted — a one-paragraph "how to
re-instrument" recipe so the next investigator rebuilds the rig in minutes.

## Why deletion beats dormancy

Dormant probes behind a toggle are nearly free at runtime but not free to
read: they are visual noise and they rot (the code around them changes, the
probe silently stops meaning what it meant). Prefer fate 1 plus a recorded
recipe over a museum of stale instrumentation. Fates 2 and 3 are for probes
whose meaning is worth maintaining.

## Checklist

- [ ] Toggle existed before the first probe
- [ ] Tag-prefix grep on the final diff returns nothing unintended
- [ ] Every probe explicitly deleted or promoted (no fourth fate)
- [ ] Dump directory removed; re-instrumentation recipe recorded
- [ ] At least one tripwire/divergence considered for promotion to a test
