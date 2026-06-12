# Principle 5 — Real-time-safe observation

## The rule

Inside a real-time callback (audio process(), render loop, interrupt-adjacent
code), printf IS the bug. No allocation, no locks, no blocking I/O, no string
formatting in the hot path. Observe with primitives whose cost is nanoseconds,
and move formatting to another thread.

This is the Heisenberg clause of the whole skill: every observation must cost
less than the timing slack of the path it observes, or the act of looking
changes what you see.

## The primitive ladder (cheapest first)

1. **Relaxed atomic counters.** Answer "did X happen / how often":

   ```cpp
   static std::atomic<uint64_t> gsUnderruns{0};
   // in callback:
   gsUnderruns.fetch_add(1, std::memory_order_relaxed);
   // drain thread, once per second:
   fwprintf(stderr, L"[GS-rt1] underruns=%llu\n", gsUnderruns.exchange(0));
   ```

   Cost: one uncontended atomic add. This alone resolves a surprising share
   of "is the callback even hitting this branch?" questions.

2. **Latest-state slot.** A small POD struct double-buffered with a version
   counter (write: bump odd → write → bump even; read: retry if odd or
   changed). Answers "what were the parameters at the last callback" without
   stopping anything.

3. **Preallocated SPSC ring buffer of fixed-size records.** The full event
   stream, real-time safe:

   - Allocate the ring and its records up front (power-of-two size).
   - Callback writes a POD record (tag id, frame counter, two or three
     floats) and advances the head; if full, increment a dropped-counter
     and move on — NEVER block, never resize.
   - A drain thread formats records into principle-2 lines on stderr.

   Records carry numeric tag ids, not strings; the drain thread owns the
   id→name table.

4. **Frame-indexed scratch array.** When per-frame values are needed for a
   bounded window: a preallocated array indexed by `frame % N`, dumped after
   the run (principle 4). Zero coordination cost.

## Hard prohibitions in the hot path

- `malloc`/`new`, `std::string`, `std::vector` growth, `wstring` formatting
- mutexes, condition variables, file or console I/O, OutputDebugString
- anything that can page-fault on first touch: pre-touch buffers at init
  (the platform's real-time allocator exists for exactly this reason)

## Verifying the observer

Run the golden input WITH observation enabled and confirm the failure
signature (and the dropout/underrun counters) match the unobserved run.
If observation changes the pattern, drop down a rung on the ladder.

## Checklist

- [ ] Zero alloc/lock/IO/formatting inside the callback
- [ ] Ring buffer overflow handled by drop-and-count, never block
- [ ] Formatting and file writes only in the drain thread
- [ ] Observer overhead verified against an unobserved run
