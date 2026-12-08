# Resume tracker — syncd

How this file works:
- **Current bullets** say only what is built and measured today. Claude revises them after every commit, every `perf` report and every change you make yourself.
- **Target bullets** show where the project is heading. Their `[X]` numbers get filled in from `./bench.sh` and `perf` results. Don't use one until it's true.
- **Evidence log** records the source of every claim (commit, test or benchmark), so you can back each bullet up in an interview.

## Project line

**syncd — Local-First Deduplicated File Sync Engine** · Python (stdlib only), Linux · `github.com/<you>/syncd`

## Current bullets (as of 2026-12-08)

_None yet._ The design and roadmap are done (`docs/DESIGN.md`), and no code is written yet. The first bullet arrives with the content-addressed store (W1-02/03).

## Target bullets (end of Week 6; numbers come from `bench.sh`)

Pick 3–4 of these.

- **Engineered** a crash-safe, peer-to-peer file sync daemon in pure Python (stdlib only) that combines Linux inotify (via ctypes), Rabin-Karp content-defined chunking and a Git-style Merkle DAG. A 1 KB insert at the head of a 100 MB file re-sent [X] KB over TCP vs. [Y] MB with fixed-size blocks ([Z]% chunk reuse).
- **Designed** a single-threaded epoll event loop and binary TCP protocol (CRC32-checked length-prefixed frames, credit-based backpressure, Bloom-filter chunk negotiation) that synced a [N] GB tree at [T] MB/s with [R] MB peak RSS under a 64 MB cgroup cap.
- **Guaranteed** crash consistency with syncfs/fsync barriers and atomic rename/renameat2 commits. [K] randomized SIGKILLs mid-transfer left zero torn or corrupt files, verified by a full SHA-256 audit.
- **Detected** 100% of concurrent offline edits across [P] randomized partition trials using per-file version vectors, and resolved them into deterministic conflict copies with zero lost versions.
- **Optimized** the pure-Python rolling hash [F]× ([A] → [B] MB/s) by vectorizing it with big-integer SWAR arithmetic, guided by cProfile and CPython bytecode (`dis`) analysis.
- **Built** a memory-bounded mark-and-sweep garbage collector with a Bloom-filter mark set ([b] vs. [s] bytes per object for a hash set) that reclaims orphaned chunks while transfers run.

## Skills shown so far

Add a skill only once the code really uses it.

_None yet._

## Evidence log

| Date | Commit / ID | What was built or measured | Evidence |
|---|---|---|---|
| 2026-12-08 | docs | Design doc and 6-week, ~110-commit roadmap | `docs/DESIGN.md` |
