What method is more token-expensive for you: pure code analysis or adding debug code + building + testing?

Answer:

Building + testing is far more token-expensive for me.

Reasons, based on this session:

- **Build/test output is huge and noisy.** MTR/server startup dumps hundreds of lines (InnoDB notes, plugin-disabled messages, warnings). You saw me repeatedly fight to filter `[Note]`/`InnoDB`/`Plugin` lines just to find a two-line query result. Every one of those dumps lands in my context and costs tokens.
- **It's iterative.** A build isn't one call — it's edit → compile → run → the result gets buried → re-run with different filters → a flaky bootstrap error → retry. Each loop is another full round-trip of tool output. Debug-code adds even more: instrument, rebuild, capture, then revert.
- **Compile/link steps are slow and re-emit progress**, and failures (like the `sys.format_pico_time` bootstrap breakage) spawn extra diagnostic detours.

Pure code analysis is comparatively cheap:

- I read a **targeted** slice — `sed -n`/`awk` on one function, a scoped `grep` — and get exactly the lines I asked for, nothing else.
- No retry loops, no environment fragility, no revert step.
- Most of the "cost" is reasoning, which is cheap relative to dumping build logs into context.

The catch: analysis is only cheaper when it's *conclusive*. If I have to guess and the guess is wrong, I burn tokens on a wrong path — whereas a test gives ground truth in one (noisy but decisive) shot. In this session the decisive facts (the `HA_STATE_RNEXT_SAME` resurrection, the heap `current_hash_ptr` clobber) came from reading `mi_rnext_same.c`, `mi_update.c`, `mi_extra.c`, `heap_update`/`heap_rnext` — all pure analysis, and that was both cheaper and cleaner than the MTR runs, which mostly produced log noise and an environment failure.

So: prefer pure analysis; reserve build+test for confirming a conclusion I can't reach by reading, or when engine behavior is genuinely non-obvious from source.