# syncd — design document

**syncd is a crash-safe, deduplicating file-sync daemon for Linux, written in pure Python. It keeps folders identical across machines while using less than 64 MB of RAM.**

| | |
|---|---|
| Status | Planned. Implementation starts at W1-01 (§10) |
| Spec | `localfirstdedupfilesyncengine.pdf` (kept locally, not committed) |
| Language | Python 3.10+, standard library only. Developed on CPython 3.14.4 |
| Platform | Linux only: inotify, epoll, syncfs, renameat2, /proc, cgroups v2 |
| Schedule | 6 weeks × 7 days × 9 h = 63 h/week, about 3 commits a day |
| Size | About 110 commits of 70–80 lines each, roughly 7,500 lines of Python including tests |

Contents: 1 What we're building · 2 The finished product · 3 Requirements · 4 Architecture · 5 Data model · 6 Wire protocol · 7 Algorithms · 8 Invariants · 9 Testing and benchmarks · 10 Roadmap · 11 How we work · 12 Risks · 13 Stretch goals · 14 Glossary

---

## 1. What we're building

syncd watches a folder. When a file changes, syncd cuts it into chunks, stores each new chunk once, and sends each peer only the chunks that peer is missing.

If two machines change the same file while disconnected, syncd keeps both versions. Neither one silently overwrites the other.

Killing syncd at any moment, even in the middle of a transfer, never leaves a half-written file behind.

In one line, syncd combines three familiar tools:
- **Dropbox**: a live synced folder.
- **Git**: content-addressed objects in a Merkle tree.
- **rsync**: send only the parts that changed.

Three ideas do most of the work:

1. **Content-defined chunking.** Files are cut where the bytes themselves say so, using a Rabin-Karp rolling hash, not at fixed offsets. Inserting 1 KB at the start of a 100 MB file changes one or two chunks. With fixed offsets it would change all ~3,000 blocks.
2. **Content addressing.** Every chunk, file description and directory listing is stored under the SHA-256 hash of its bytes. Identical data is stored and sent once. Two whole folders can be compared by comparing a single hash.
3. **Version vectors.** Every file version records how many edits it has seen from each machine. That lets syncd tell "newer" apart from "edited on both sides while offline", without trusting anyone's clock.

What you'll learn along the way:
- Linux file events and durability
- rolling hashes, Merkle trees and Bloom filters
- binary protocols over TCP, event loops and flow control
- vector clocks
- garbage collection and crash consistency
- working inside a hard memory budget

---

## 2. The finished product

**A daemon and a command-line tool.**

```text
syncd run    DIR --listen HOST:PORT --peer HOST:PORT ... [--metrics HOST:PORT]
                 [--chunker cdc|fixed] [--secret-file FILE]
syncd status DIR [--json]   root hash, peers, queue depth, dedup ratio, bytes saved, peak RSS
syncd diff   DIR            what a sync would change right now (a dry-run Merkle walk)
syncd gc     DIR            mark-and-sweep now; prints objects and bytes reclaimed
syncd verify DIR [--deep]   re-hash every object; --deep also checks the folder against the index
syncd log    DIR PATH       version history of one file
syncd serve / pull / push   one-shot transfers (from Week 1, kept for benchmarks)
```

**An HTTP endpoint.** `/metrics` (Prometheus text) and `/metrics.json` report the dedup ratio, bytes saved, chunk throughput and peak RSS.

**One command, `./bench.sh`.** It runs three benchmarks on this machine:

| Benchmark | What it does | Passes when |
|---|---|---|
| Dedup | Syncs a 100 MB file, inserts 1 KB at its start, syncs again, and counts the bytes on the TCP connection | CDC reuses > 95 % of chunks (fixed-size blocks re-send nearly everything) |
| Memory ceiling | Syncs a 2 GB tree with both daemons in a cgroup capped at `MemoryMax=64M`, swap off, pinned to 2 CPUs | The sync finishes, peak RSS stays < 64 MB, and throughput is reported |
| Crash and partition | SIGKILLs the receiver at random moments mid-transfer. Separately, edits the same files on two disconnected peers, then reconnects them | 0 torn or corrupt files, and 100 % of concurrent edits are kept as conflict copies |

**A README** with the architecture diagram, the memory and failure invariants (§8), and the measured numbers.

**Resume bullets** backed by those numbers, in `docs/RESUME.md`.

---

## 3. Requirements

**Functional**

| ID | Requirement |
|---|---|
| F1 | Sync a directory tree between peers over TCP, in both directions. This covers file contents, new and deleted files and directories, renames, permission bits and modification times |
| F2 | Notice local changes through kernel events (inotify), not by polling |
| F3 | Send only the chunks a peer doesn't already have |
| F4 | Detect concurrent edits with version vectors, and keep both versions as deterministic conflict copies |
| F5 | Control and inspect the daemon through a CLI that talks over a UNIX socket: `status`, `diff`, `gc`, `verify`, `log` |
| F6 | Export metrics: dedup ratio, bytes saved, chunk throughput and peak RSS |

**Non-functional**

| ID | Requirement |
|---|---|
| N1 | Standard library only, no pip packages. Use `ctypes` for the syscalls Python doesn't wrap: inotify, syncfs and renameat2 |
| N2 | Linux only |
| N3 | Daemon RSS stays under 64 MB whatever the file or tree size. Everything streams, and every buffer and queue has a fixed bound |
| N4 | A SIGKILL or power loss at any instant leaves no torn file and no corrupt object |
| N5 | One thread. A single epoll loop multiplexes inotify, peer sockets, the control socket and the metrics socket |

**Not in scope:**
- Windows and macOS
- encryption at rest
- NAT traversal and peer discovery
- live collaborative editing
- symlinks, device files, xattrs and ACLs (skipped with a warning)
- TLS (a stretch goal; `ssl` is in the stdlib)

---

## 4. Architecture

There are four layers, bottom-up, as in the spec. Each layer only calls the layers below it.

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ LAYER 4  CLI, conflict resolver & telemetry                              │
│   cli.py ◄─ UNIX socket ─► net/control.py      daemon.py                 │
│   distributed/vclock.py + conflict.py          metrics.py ─► net/http.py │
├──────────────────────────────────────────────────────────────────────────┤
│ LAYER 3  wire protocol & event loop (one thread, selectors = epoll)      │
│   net/loop.py   net/framing.py   net/protocol.py   net/conn.py           │
│   net/credit.py   distributed/session.py   walk.py   peers.py            │
├──────────────────────────────────────────────────────────────────────────┤
│ LAYER 2  dedup & tree diffing                                            │
│   algo/chunker.py (Rabin-Karp CDC)   algo/merkle.py   algo/bloom.py      │
│   scanner.py (changed files → chunks → manifests → trees)                │
├──────────────────────────────────────────────────────────────────────────┤
│ LAYER 1  Linux VFS & crash-safe store                                    │
│   os_linux/inotify.py (ctypes)   os_linux/atomic.py   os_linux/proc.py   │
│   storage/cas.py (256 shards)   storage/manifest.py   storage/index.py   │
│   storage/gc.py   storage/verify.py                                      │
└──────────────────────────────────────────────────────────────────────────┘
          Linux kernel: inotify · epoll · page cache · ext4 · cgroups
```

The code layout follows the spec's layout. It adds `scanner.py`, `daemon.py` and a few helpers. `Wn` marks the week each piece is built.

```text
syncd/
├── __main__.py, cli.py     command line (W1, grows every week)
├── daemon.py               wires everything onto the event loop (W3–W6)
├── scanner.py              changed paths → chunks → manifests → trees (W3)
├── ignore.py               editor temp files, .syncdignore (W3)
├── metrics.py              counters, rates, peak RSS (W6)
├── os_linux/
│   ├── atomic.py           temp + fsync + rename, syncfs barriers, renameat2 (W2, W4)
│   ├── inotify.py          ctypes inotify + recursive tree watcher (W3)
│   └── proc.py             RSS, peak RSS, cgroup memory (W2)
├── storage/
│   ├── cas.py              content-addressed objects, 256 shards, zlib (W1, W2)
│   ├── manifest.py         file = list of chunks; pages for huge files (W1, W2)
│   ├── snapshot.py         folder ⇄ tree objects (W1)
│   ├── index.py            sqlite: records, stat cache, tree ids, version log (W3, W5)
│   ├── gc.py               mark-and-sweep garbage collector (W5)
│   └── verify.py           integrity checks (W5)
├── algo/
│   ├── chunker.py          fixed-size and Rabin-Karp CDC, scalar + vectorized (W1, W2)
│   ├── merkle.py           tree-object format, big-directory buckets (W1, W3)
│   └── bloom.py            Bloom and counting Bloom filters (W4)
├── net/
│   ├── framing.py          12-byte header, CRC32, incremental decoder (W1, W3)
│   ├── protocol.py         message types and payload codecs (W1, W3, W4)
│   ├── loop.py             epoll event loop, timers, tasks, signals (W3)
│   ├── conn.py             non-blocking framed connection with watermarks (W3)
│   ├── credit.py           credit-based flow control (W4)
│   ├── control.py          UNIX-socket control server and client (W3)
│   └── http.py             /metrics endpoint (W6)
├── distributed/
│   ├── transfer.py         Week 1 blocking push/pull (replaced in W3)
│   ├── walk.py             Merkle reconciliation (W3)
│   ├── session.py          per-peer protocol state machine (W3, W4)
│   ├── peers.py            listen, connect, reconnect, auth (W4)
│   ├── vclock.py           version vectors (W4)
│   └── conflict.py         conflict rules and conflict copies (W4)
└── bench/                  bench.sh, harness, workloads, dedup / memory / chaos (W1–W6)
tests/                      unittest suites: one per module, plus integration tests
docs/                       DESIGN.md, RESUME.md, explanations/, perf/
bench.sh                    one-command benchmark entry point (W6)
```

### Life of one edit

```text
 machine A                                                machine B
 you save notes.md
 inotify IN_CLOSE_WRITE → debounce (150 ms)
 scanner: stat differs from the cache → Rabin-Karp chunks
   → new chunks into the CAS (chunks it already has are skipped)
   → manifest → tree objects up to a new root → sqlite commit

        ── ROOT(new root) ─────────────────────────────►  roots differ: Merkle walk
        ◄─ WANT(subtrees whose ids differ) ────────────   one round trip per level
        ── OBJ(tree), OBJ(tree), … ────────────────────►
                                                          version vectors decide:
                                                          adopt, merge or conflict copy
        ◄─ GET(manifest of notes.md) ──────────────────
        ── OBJ(manifest), OBJ(each chunk that B's ─────►
           Bloom filter says B lacks), DONE
        ◄─ WANT(chunks still missing) ─────────────────   Bloom false positives only
        ◄─ CREDIT(bytes written to disk) ──────────────   keeps A's sending bounded
                                                          temp file → fsync → rename
                                                          → sqlite commit
                                                          now B's root == A's root
```

---

## 5. Data model

### 5.1 Objects

Everything syncd stores or sends is an immutable **object**, named by the SHA-256 of its raw bytes:

- **id**: 32 bytes, shown as 64 hex characters.
- **path**: `.syncd/objects/ab/cdef…`. The first 2 hex characters pick one of 256 shard directories, like `.git/objects`. Sharding keeps every directory small, so lookups stay fast even without ext4's hashed directory index, and GC can work through one shard at a time.
- **on disk** (from W2-10): a 5-byte header, `struct "!BI"`, holding the codec (0 = raw, 1 = zlib) and the raw length. The payload follows.
- **written once**: temp file → flush → rename into place. Never modified afterwards.
- **at most 1 MiB** of raw data, so no frame, buffer or object read ever needs more than that.

The objects link into a Merkle DAG: a tree of hashes in which shared pieces are stored only once.

```text
root tree ──┬── "notes/" ──── tree ──┬── "todo.md"  ── manifest ── chunk, chunk
            │                        └── "old.md"   ── tombstone (deleted; version vector only)
            └── "disk.img" ── manifest ──┬── page ── chunk, chunk, … (≤ 2,048 entries)
                                         └── page ── chunk, chunk, …
```

| Kind | One per | Contents |
|---|---|---|
| chunk | 8–128 KiB piece of file data | the raw bytes |
| manifest | file version | Magic `SYNCDMF1`, file size, chunk count, then `(chunk id, length)` entries. Above 2,048 chunks (~80 MB) it lists page ids instead (W2-16) |
| page | up to 2,048 manifest entries | `(chunk id, length)` entries. A page ends where a chunk id's last byte is 0, so page boundaries are content-defined too, and one edit disturbs one page |
| tree | directory, or one bucket of a big directory | Magic `SYNCDTR1`, then entries sorted by name bytes. Each entry has a kind (file, dir, tombstone or bucket) and a name. Files add mode, size, mtime_ns, manifest id, origin node and version vector; dirs add the subtree id |

A tree's id covers its entries, and every entry covers its child's id. So the root tree's id fingerprints the whole folder: **equal roots mean equal folders.**

### 5.2 Local index (sqlite, from W3-12)

```text
files  path PK, parent, record BLOB                          what we last scanned or synced
       st_dev, st_ino, st_size, st_mtime_ns, st_ctime_ns     stat cache: skip unchanged files
       scanned_ns                                            for the racy-clean rule (§7.8)
dirs   path PK, tree_id BLOB, dirty                          current tree object per directory
log    seq PK, path, manifest BLOB, vv BLOB, ts_ns           version history: GC roots, `syncd log`
meta   key PK, value                                         node id, current root, clean-shutdown flag
```

Settings:
- `journal_mode=WAL`
- `synchronous=FULL`, so a commit is on disk when it returns
- `cache_size=-4096`, a 4 MiB page cache

### 5.3 State directory

```text
<folder>/.syncd/
├── objects/00 … ff/   content-addressed objects
├── index.db           sqlite index (+ index.db-wal, index.db-shm)
└── lock               flock(2): one daemon per folder
```

---

## 6. Wire protocol

Every message is a **frame**: a 12-byte header, `struct "!2sBBII"`, followed by the payload.

| Field | Size | Value |
|---|---|---|
| magic | 2 B | `SY` |
| version | 1 B | `1` |
| type | 1 B | message type (below) |
| length | 4 B | payload length, at most 1 MiB + 64 KiB |
| crc32 | 4 B | `zlib.crc32(payload)` |

TCP already checksums packets. The CRC is there to catch bugs in our own framing and buffers. A wrong magic or version means the stream has lost its place, so the connection is dropped rather than misread.

| Type | Message | Payload | Sent |
|---|---|---|---|
| 1 | HELLO | protocol version, node id, current root, receive window, nonce, chunker settings | first, by both sides |
| 2 | AUTH | HMAC-SHA256(shared secret, both nonces + node id) | after HELLO, if a secret is set (W4-16) |
| 3 | ROOT | new root id | on a local change, and by the anti-entropy timer |
| 4 | BLOOM | filter size, hash count, bits (split across frames if large) | after HELLO (W4-10) |
| 5 | WANT | list of object ids | by the side that needs objects |
| 6 | GET | a manifest id, meaning "send it, plus the chunks you think I lack" | by the side that needs objects (W4-10) |
| 7 | OBJ | object id + encoded object | by the side that has them |
| 8 | MISSING | an object id the responder doesn't have | by the side that has them |
| 9 | DONE | end of a WANT batch or a GET push | by the side that has them |
| 10 | CREDIT | bytes granted | by the receiver (W4-12) |
| 11, 12 | PING, PONG | (none) | keepalive |
| 13 | ERROR | code, text | either side |
| 14 | BYE | (none) | clean shutdown |

Week 1 implements HELLO, ROOT, WANT, OBJ, MISSING, DONE and ERROR over blocking sockets. Week 3 moves them onto non-blocking sockets in the event loop, and Week 4 adds the rest.

---

## 7. Algorithms

### 7.1 Content-defined chunking (Rabin-Karp)

Fixed-size blocks break on insertions. Insert one byte at offset 0 and every block boundary shifts by one, so every block hash changes.

CDC cuts wherever the hash of the **last 64 bytes** has its low 15 bits equal to zero. A boundary depends only on nearby bytes, so after an insertion the cuts line up again right after the edited region.

```text
H(i) = ( T[b(i)]·B^0 + T[b(i−1)]·B^1 + … + T[b(i−63)]·B^63 )  mod 2^15
roll:  H(i) = H(i−1)·B + T[b(i)] − T[b(i−64)]·B^64             (mod 2^15)
cut after byte i  ⇔  H(i) = 0  and the chunk is ≥ 8 KiB;  forced cut at 128 KiB
```

- `T` maps each byte value to a fixed random 15-bit number, so text and other low-entropy data still hash evenly.
- `B` is an odd constant.
- Only the low 15 bits decide a cut, and arithmetic mod 2^15 keeps exactly those bits. So no bigger number is ever needed.
- Expected chunk size is 8 KiB minimum + 32 KiB average gap ≈ **40 KiB**, inside the spec's 16–64 KB range.

**Speed.** A plain per-byte Python loop runs at 6–9 MB/s on this machine, so the fast path computes every hash in a 128 KiB block at once:

```text
X = one big int with T[b(i)] in 32-bit slot i            (a slot per byte of the block)
for w in 1, 2, 4, 8, 16, 32:
    X = (X + (X << 32·w) · (B^w mod 2^15)) & MASK         MASK keeps 15 bits of every slot
→ slot i now holds H(i); all-zero slots are cut candidates (found with bytes.find)
```

- Each pass doubles the number of window bytes each slot has summed: 1 → 2 → 4 → … → 64.
- Each pass is a handful of big-int operations, and CPython runs each one as a single C loop over the whole number.
- Values stay below 2^31 inside 32-bit slots, so slots never carry into each other.
- A throwaway prototype reached ~42 MB/s, about 5× the plain loop. This is the "integer bitmasks" trick the spec hints at.
- The scalar version stays as the test oracle: both must produce identical cuts.

### 7.2 Merkle reconciliation

- A peer first compares its root id with the other side's. If they are equal, the folders are equal and the walk is over.
- Otherwise it fetches the other root tree and compares it entry by entry. It descends only into children whose ids differ.
- All requests for one level go out in a single WANT batch. One changed file deep in the tree therefore costs one round trip per level: O(depth), which is O(log N) for a balanced tree. It moves O(changes × depth) objects, never O(N).
- A directory with more than 256 entries is split into 256 buckets by a hash of each name. An edit in a 100,000-file directory then rewrites and sends one ~400-entry bucket, not the whole listing.

### 7.3 Bloom-filter chunk negotiation

- Each peer sends the other a Bloom filter of the object ids it holds. That costs about 1.2 bytes per object at a 1 % false-positive rate.
- When asked for a manifest (GET), the sender also pushes, straight away, every chunk the filter says the receiver definitely lacks. Bloom filters never give false negatives. Then it sends DONE.
- The receiver WANTs only what it still misses: the filter's ~1 % false positives.
- This saves a round trip per batch of files and most of the WANT traffic. Correctness never depends on the filter.
- The local filter has to shrink when GC deletes objects. A plain Bloom filter can't delete, so syncd keeps a **counting** Bloom filter (4-bit counters) and collapses it to plain bits for the wire.

### 7.4 Version vectors and conflicts

Each node has a random 8-byte id. Each file version carries a version vector `{node: edit count}`, and a local edit increments this node's entry. syncd compares the local and remote vectors and acts on the result:

| Local vs remote | Same content? | Action |
|---|---|---|
| no local version | (any) | adopt the remote version (a delete included) |
| remote is newer | (any) | adopt the remote version (a delete included) |
| local is newer or equal | (any) | keep local; the peer will pull ours |
| concurrent (each side has edits the other lacks) | yes | merge the vectors; no file changes |
| concurrent, one side deleted | (any) | the edit wins and the deletion is undone; vectors merged |
| concurrent | no | **conflict**: the winner keeps the name, the loser becomes `name.sync-conflict-YYYYMMDD-HHMMSS-<node>.ext`, vectors merged |

The winner is the version with the larger `(mtime, origin node id, manifest id)`. Both peers compute the same answer on their own, so they converge without any extra messages.

Wall-clock time only breaks ties and names files. It never decides which edit came first, so clock skew can't lose data.

### 7.5 Credit-based backpressure

- The receiver advertises a window (4 MiB) in HELLO.
- The sender subtracts the size of each OBJ it sends and stops when the window is used up.
- The receiver sends `CREDIT(n)` once it has written n bytes to disk, batched every ¼ window.
- So at most 4 MiB per peer is in flight or buffered, however slow the receiver's disk is.
- Socket buffers are capped at 256 KiB, and the send queue pauses above 1 MiB. Together these give every peer a fixed memory ceiling.
- HTTP/2 and QUIC flow-control windows use the same idea.

### 7.6 Mark-and-sweep garbage collection

**Roots.** The current tree, the last 5 versions of every file (from the version log), and objects pinned by in-flight transfers.

**Mark.** Walk from the roots through trees → manifests → pages → chunks, putting every id reached into the mark set.

**Sweep.** Go through the 256 shards one at a time. Delete objects that are unmarked and older than a 60-second grace period.

**No blocking.** GC runs on the event loop in ~20 ms slices. While it runs, every object that is stored or looked up is added to the mark set (a *write barrier*), so a chunk that arrives mid-GC can't be swept.

**Memory.**
- A Python `set` costs ~100 bytes per object.
- The final version uses a Bloom filter at 0.1 % false positives, ~1.8 bytes per object.
- A false positive only keeps one garbage object until the next run.
- Each run uses a new random seed, so no garbage object survives forever.

### 7.7 Crash-safe commit protocol

To store a batch of objects and files:

1. Write each new object or file to a temp file (`.syncd-tmp-…`) in its final directory.
2. **Barrier:** call `syncfs`. One syscall flushes the whole filesystem, about 25× cheaper here than one `fsync` per file.
3. `rename` each temp file to its final name. This is atomic: readers see the old file or the new one, never a mix.
4. **Barrier** again, which makes the renamed directory entries durable.
5. Commit the sqlite transaction that refers to the new objects and files.

What a crash leaves behind depends on when it happens:
- Before step 3: only temp files, which are deleted at startup.
- Between steps 3 and 5: complete objects that nothing references yet (GC deletes them), and placed files the index doesn't know about yet (the startup rescan picks them up).
- No crash point leaves a torn file or a reference to a missing object.

### 7.8 Change detection

- **Watching.** inotify watches every directory under the sync root, and only that root: the kernel allows 65,536 watches here.
- **Events.** IN_CLOSE_WRITE, IN_MOVED_FROM/TO, IN_CREATE and IN_DELETE put paths on a queue.
- **Debounce.** A 150 ms debounce, extended by new events and capped at 2 s, absorbs editors' save bursts. Editor temp files are ignored.
- **Stat cache.** The scanner compares `lstat` with the index's stat cache (dev, inode, size, mtime_ns, ctime_ns), and re-chunks only changed files. It stats again after hashing and retries if the file changed meanwhile.
- **Racy-clean rule** (borrowed from Git). A file modified within ~2 s of the last scan is re-hashed even if its stat looks unchanged, because a second write in the same timestamp tick can be invisible.
- **Fallback.** A full event queue (IN_Q_OVERFLOW) or hitting the watch limit (ENOSPC) triggers a full rescan. The stat cache keeps rescans cheap.

---

## 8. Invariants

### 8.1 Memory: stay under 64 MB

| Item | Bound | How |
|---|---|---|
| Interpreter + stdlib modules | 19.4 MB (measured) | fixed cost |
| syncd's own code and small state | ~3 MB | no per-file Python objects (see below) |
| sqlite page cache | 4 MiB | `cache_size=-4096` |
| Chunker working set | ≤ 4 MiB | 128 KiB blocks, never whole files |
| Per peer: receive window + send queue | 4 MiB + 1 MiB | credits and watermarks |
| Largest frame being decoded | ~2 MiB | 1 MiB max object, paged manifests |
| Presence filter (1 M objects, 1 %) | ~4.8 MB | counting Bloom, 4 bits per counter |
| GC mark filter (1 M objects, 0.1 %) | ~1.8 MB | Bloom instead of `set` |
| **Total, 2 peers, 1 M objects (~40 GB)** | **~49 MB** | leaves ~15 MB headroom |

Rules that keep the table true:
- Never read a whole file.
- Never keep one Python object per file or per chunk. Lists of those live in sqlite or in packed `bytes`.
- Every queue has a byte bound.

Under a cgroup cap the kernel also charges page cache and socket buffers to the group. Clean page cache is reclaimed on demand, so the real limit is anonymous memory. The benchmark therefore reports both peak RSS (`VmHWM`) and the cgroup's `memory.peak`.

### 8.2 Failure: nothing torn, nothing lost

| # | Invariant |
|---|---|
| I1 | An object under `objects/xx/` is complete and durable. A crash leaves at most temp files, which are removed at startup |
| I2 | A synced file is replaced only by renaming a fully written, flushed temp file in the same directory. Readers see the old content or the new content, never a mix |
| I3 | The index commits only after every object it references is durable. A crash can leave unreferenced objects (GC reclaims them), never a reference to a missing object |
| I4 | syncd never overwrites a file that changed since it was last scanned. It uses `renameat2` EXCHANGE plus a check, or NOREPLACE for new files. If it loses the race, it puts the file back and rescans |
| I5 | Concurrent versions (by version vector) always produce a conflict copy. The rules are deterministic, so both peers make the same choice without talking |
| I6 | Corruption is detected: every object is checked against its SHA-256 on read, and every frame against its CRC32 |
| I7 | GC never deletes a reachable or in-flight object, thanks to the write barrier, pins and the grace period |

---

## 9. Testing and benchmarks

- **Unit tests:** `unittest` from the stdlib, one file per module, run with `python -m unittest`. Randomized tests use fixed seeds so failures reproduce.
- **Integration tests:** two daemons on loopback, either in one process (fast and deterministic) or as real processes (needed for SIGKILL tests).
- **Benchmarks:** `syncd/bench/`, run by `./bench.sh`. Data goes in `.bench-data/` inside the repo, which is git-ignored, because `/tmp` on this machine is RAM (tmpfs).
- **Every commit** ships with passing tests.

### This machine (measured 2026-12-08)

| | |
|---|---|
| CPU | Intel i7-10750H, 6 cores / 12 threads. Benchmarks pin the daemons to 2 CPUs with `taskset` to match the spec's dual-core target |
| RAM | 7.8 GB; `/tmp` is tmpfs |
| Disk | NVMe, ext4, 83 GB free |
| Python | CPython 3.14.4. The interpreter plus the stdlib modules syncd imports already takes **19.4 MB RSS**, 30 % of the budget before any work is done |
| inotify | `max_user_watches` 65,536, `max_queued_events` 16,384 |
| cgroups | `systemd-run --user --scope -p MemoryMax=64M -p MemorySwapMax=0` works. A 100 MB allocation inside it is OOM-killed (exit 137) |

### Prototype measurements (2026-12-07, a throwaway prototype on this machine)

| Operation | Result | What it means for the design |
|---|---|---|
| SHA-256 (`hashlib`) | ~541 MB/s | hashing is never the bottleneck |
| Rolling hash, plain Python loop | 5.7–8.8 MB/s | too slow, so vectorize (W2-05) |
| Rolling hash, big-int vectorized | ~42 MB/s | this becomes the fast path |
| zlib level 1 on random data | ~70 MB/s | skip compression for incompressible data (W2-11) |
| `fsync` of one small file | ~0.65 ms | 200 files take ~130 ms… |
| one `syncfs` covering 200 files | ~4.9 ms in total | …so batch the barriers, ~25× cheaper (W2-12) |

`perf` reports re-measure these as the real code lands.

---

## 10. Roadmap

The spec budgets 10–15 hours a week. You have 63, about 5× more. The extra time goes into depth rather than speed:
- tests for every module
- an explanation of every line
- perf reports with bytecode
- the hardening the spec leaves implicit: paged manifests, safe placement, crash recovery

The plan is **about 3 commits a day**, each one roadmap item of 70–80 lines.
- **If you're faster,** pull items forward or take something from §13.
- **If you're slower,** every week ends with review and buffer time.

Every commit message names its roadmap ID. `git log --oneline` is therefore the progress report.

### Week 1 — Vertical slice (days 1–7)

**Spec goal:** build the CAS store, a fixed-size chunker, and basic TCP push/pull between two local directories on loopback.

**Demo:**
1. Run `syncd serve A --port 7700` in one terminal and `syncd pull 127.0.0.1:7700 B` in another. B becomes a copy of A.
2. Pull again: almost nothing is sent.
3. Insert 1 KB at the start of a big file and pull: fixed-size chunks re-send the whole file. That is the problem Week 2 solves.

| Day | ID | What gets built |
|---|---|---|
| 1 | W1-01 | Project skeleton: `pyproject.toml`, the `syncd` package, `python -m syncd --version`, and a smoke test that `python -m unittest` runs |
| 1 | W1-02 | `storage/cas.py`: an object store keyed by SHA-256 with 256 shard directories. `put`, `get` and `has`; writes go through a temp file + rename |
| 1 | W1-03 | `tests/test_cas.py`: round trip, identical data stored once, shard layout, an unknown id raises |
| 2 | W1-04 | `algo/chunker.py`: `FixedChunker` streams any file through one reusable buffer (`readinto` + `memoryview`). Tests included |
| 2 | W1-05 | `storage/manifest.py`: a binary manifest (header + packed `(chunk id, length)` entries). Store a file as chunks + a manifest, and restore it |
| 2 | W1-06 | `tests/test_manifest.py`: empty, 1-byte, exact-multiple and odd-size files; identical files share chunks |
| 3 | W1-07 | `algo/merkle.py`: tree objects, one per directory, with canonical name-sorted entries. This is the Merkle DAG |
| 3 | W1-08 | `storage/snapshot.py`: walk a directory bottom-up into tree objects to get one root id. Skip symlinks, special files and `.syncd/` |
| 3 | W1-09 | `checkout` (root id → empty directory), plus a round-trip test: snapshot → checkout → snapshot gives the same root id |
| 4 | W1-10 | `net/framing.py`: the 12-byte header (magic, version, type, length, crc32), an encoder, and a blocking `read_frame` that handles short reads |
| 4 | W1-11 | `tests/test_framing.py` over `socket.socketpair()`: one-byte-at-a-time delivery, bad magic, bad CRC, oversize, EOF mid-frame |
| 4 | W1-12 | `net/protocol.py`: message types and payload codecs for HELLO, ROOT, WANT, OBJ, MISSING, DONE and ERROR |
| 5 | W1-13 | `distributed/transfer.py`, server side: answer WANT batches with OBJ / MISSING, then DONE |
| 5 | W1-14 | `distributed/transfer.py`, client side: pull a root level by level, fetching only objects it lacks and verifying every hash |
| 5 | W1-15 | `tests/test_transfer.py`: a server thread on loopback, a full pull, and a second pull that fetches no chunks |
| 6 | W1-16 | `cli.py`: `syncd snapshot DIR`, `syncd serve DIR --port N`, `syncd pull HOST:PORT DIR`. State lives in `DIR/.syncd/`, including the last root pulled |
| 6 | W1-17 | Checkout onto an existing directory: compare old and new roots, write changed files, create directories, and delete what the source deleted. Files syncd never wrote are left alone |
| 6 | W1-18 | End-to-end test with real processes: serve A, pull into B, edit A, pull again, and check that B mirrors A |
| 7 | W1-19 | `syncd push`: the same connection with the roles reversed |
| 7 | W1-20 | Byte counters on the wire, plus `bench/dedup_fixed.py`: 1 KB inserted at the start of a file makes fixed chunks re-send almost everything |
| 7 | W1-21 | Week review: fixes, README quick-start, resume bullets |

### Week 2 — Rolling CDC and durability (days 8–14)

**Spec goal:** replace fixed chunks with Rabin-Karp CDC, add atomic fsync + rename commits, and prove the dedup savings on byte insertions.

**Demo:**
1. `bench/dedup.py` takes a 100 MB file with 1 KB inserted at the start and prints the bytes sent over TCP with CDC vs with fixed chunks.
2. Kill tests that never leave a torn file.

| Day | ID | What gets built |
|---|---|---|
| 8 | W2-01 | Scalar Rabin-Karp rolling hash over a 64-byte window: byte table, odd base, arithmetic mod 2^15. Slow but obviously correct |
| 8 | W2-02 | `RabinKarpChunker`: cut where the hash is 0 (about every 32 KiB after an 8 KiB minimum), 128 KiB maximum, streaming |
| 8 | W2-03 | Tests: inserting or deleting bytes changes only nearby chunks; size bounds; determinism; average size within 16–64 KiB |
| 9 | W2-04 | `bench/dedup.py` (local only): chunk reuse after insert, delete and overwrite edits, fixed vs CDC, plus throughput in MB/s |
| 9 | W2-05 | Vectorized hash: every window hash of a 128 KiB block at once, packed into one big integer with 6 doubling passes |
| 9 | W2-06 | Vectorized cut search (all-zero 32-bit slots) wired in as the fast path. Test: cuts identical to the scalar version |
| 10 | W2-07 | The chunker can be chosen everywhere: `--chunker cdc` or `--chunker fixed`, CDC by default |
| 10 | W2-08 | `os_linux/atomic.py`: `atomic_write` (O_EXCL temp file → write → fsync → rename → fsync of the directory) |
| 10 | W2-09 | Kill tests: a child process killed between any two steps never leaves a torn file, and stale temp files get cleaned |
| 11 | W2-10 | CAS v2: a 5-byte object header (codec, raw length), zlib level 1 when it saves at least 1/16, and a hash check on every read |
| 11 | W2-11 | Adaptive compression (back off after incompressible chunks) + corruption tests (one flipped byte is caught) |
| 11 | W2-12 | Batched durability: `syncfs` via ctypes; publish = barrier → renames → barrier. Measured against one fsync per object |
| 12 | W2-13 | Atomic file materialization: assemble into a temp file next to the target, fsync, chmod + utime, rename, fsync the directory |
| 12 | W2-14 | Write ordering: objects are durable before the root that references them is recorded. Plus a kill-during-pull test |
| 12 | W2-15 | `bench/dedup.py` over TCP: a 100 MB file with 1 KB inserted at the start; bytes on the wire, CDC vs fixed. **This is the first resume number** |
| 13 | W2-16 | Manifest pages: content-defined pages of ≤ 2,048 entries, so even a 4 GB file never needs an object over 1 MiB |
| 13 | W2-17 | `os_linux/proc.py`: RSS and peak RSS from `/proc/self/status`, peak reset via `clear_refs`, and the cgroup's `memory.peak` |
| 13 | W2-18 | Tests for pages and proc; RSS stays flat while snapshotting a 1 GB file |
| 14 | W2-19 | Chunk-size study: average 8/16/32/64 KiB against dedup ratio and manifest overhead; pick the parameters and justify them |
| 14 | W2-20 | Week review: fixes, any explanations still owed, resume bullets |

### Week 3 — inotify, the epoll loop and Merkle reconciliation (days 15–21)

**Spec goal:** feed ctypes inotify events into an epoll event loop and implement O(log N) Merkle reconciliation of directory trees.

**Demo:**
1. Run `syncd run A` and `syncd run B --peer …`.
2. Save a file in A: it appears in B within a second.
3. `syncd status` and `syncd diff` work.

| Day | ID | What gets built |
|---|---|---|
| 15 | W3-01 | `os_linux/inotify.py`: ctypes bindings for `inotify_init1`, `inotify_add_watch` and `inotify_rm_watch`; parse `struct inotify_event` with `struct.unpack_from` |
| 15 | W3-02 | Tests: create, modify, close-write, move and delete events in a temp dir |
| 15 | W3-03 | `TreeWatcher`: one watch per directory and wd↔path maps. A new subdirectory is watched without missing files created in it meanwhile |
| 16 | W3-04 | `TreeWatcher`: pair `IN_MOVED_FROM`/`IN_MOVED_TO` by cookie, handle directory renames, rescan on queue overflow, fall back to polling at the watch limit (`ENOSPC`) |
| 16 | W3-05 | `ignore.py` (editor swap and temp files, `.syncd/`, `.syncdignore`) and a debounce queue (150 ms, capped at 2 s) |
| 16 | W3-06 | Tests: nested dirs, rename then edit, and an editor's save sequence producing exactly one change |
| 17 | W3-07 | `net/loop.py`: an event loop on `selectors.DefaultSelector` (epoll): readers, writers, `call_soon`, `call_later`, run and stop |
| 17 | W3-08 | Loop: self-pipe wake-up, signals via `signal.set_wakeup_fd`, and generator tasks that yield so they can share the one thread |
| 17 | W3-09 | `FrameDecoder`: incremental frame decoding for non-blocking sockets; tests split frames at random points |
| 18 | W3-10 | `net/conn.py`: a non-blocking framed connection with `recv_into`, `EAGAIN` handling, partial sends via `sendmsg`, and high/low watermarks |
| 18 | W3-11 | Tests: two connections over a socketpair inside the loop, large payloads, and a slow reader that stalls the writer without growing memory |
| 18 | W3-12 | `storage/index.py`: sqlite (WAL) holding file records, a stat cache (dev, inode, size, mtime, ctime), tree ids per directory, and the node id |
| 19 | W3-13 | `scanner.py`: rescan a path. Unchanged stat → reuse; changed → re-chunk, with a stat before and after to catch writes during hashing; gone → tombstone |
| 19 | W3-14 | Scanner: rebuild tree objects for changed directories, bottom-up, into a new root. Plus the racy-clean rule |
| 19 | W3-15 | Tests: edits change the root deterministically, and untouched files are never re-hashed |
| 20 | W3-16 | Big directories: past 256 entries, split into 256 hash buckets, so one edit rewrites about 1/256 of the listing |
| 20 | W3-17 | `daemon.py` v1 and `syncd run DIR`: watcher → debounce → scanner → new root, all on the event loop |
| 20 | W3-18 | `net/control.py`: a UNIX-socket control server (JSON lines, peer uid checked with `SO_PEERCRED`) + `syncd status` |
| 21 | W3-19 | `distributed/walk.py`: Merkle reconciliation. Compare roots and fetch only mismatched subtrees, one round trip per tree level |
| 21 | W3-20 | `distributed/session.py`: a peer session on the event loop (HELLO, ROOT, WANT/OBJ) that applies remote files atomically, one-way |
| 21 | W3-21 | A two-daemon integration test (edit A, see it in B) and `syncd diff`. `pull`/`push` are ported onto the session and the blocking Week 1 code is deleted |

### Week 4 — Version vectors, Bloom negotiation and backpressure (days 22–28)

**Spec goal:** detect offline edits as conflicts with vector clocks, negotiate chunks with Bloom filters, and add credit-based flow control.

**Demo:**
1. Disconnect two peers, edit the same file on both, then reconnect. Both versions survive, one as `report.sync-conflict-….txt`.
2. With a throttled receiver, the sender's memory stays flat.

| Day | ID | What gets built |
|---|---|---|
| 22 | W4-01 | `distributed/vclock.py`: immutable version vectors: increment, merge, compare (equal / before / after / concurrent), encode |
| 22 | W4-02 | Tests: merge is commutative, associative and idempotent, and compare is consistent (randomized, fixed seeds) |
| 22 | W4-03 | File records carry a version vector and the origin node; a local edit bumps this node's counter |
| 23 | W4-04 | `distributed/conflict.py`: the resolution rules of §7.4, the deterministic winner, conflict-copy names |
| 23 | W4-05 | Tests: one case per rule (adopt, keep, merge, edit vs delete, conflict) |
| 23 | W4-06 | Two-way sync: each peer walks the other and adopts, merges or makes a conflict copy. The loser is saved before the winner lands |
| 24 | W4-07 | Partition test: disconnect, edit on both sides, reconnect. Both versions are kept, and both peers end with identical roots |
| 24 | W4-08 | `algo/bloom.py`: a Bloom filter whose k positions come from the SHA-256 id (Kirsch–Mitzenmacher), with the optimal m and k |
| 24 | W4-09 | Counting Bloom filter (4-bit counters, delete support, collapse to plain bits for the wire) + a measured false-positive rate |
| 25 | W4-10 | Bloom negotiation: peers swap filters; senders push the chunks the receiver surely lacks, then DONE; receivers WANT the rest |
| 25 | W4-11 | Measurement: round trips and request messages with and without Bloom filters, on a repo of many small files |
| 25 | W4-12 | `net/credit.py`: a byte-based credit window (4 MiB by default) and a granter that returns credit every ¼ window |
| 26 | W4-13 | Credits in the session: the sender stops reading chunks at zero credit and resumes on CREDIT |
| 26 | W4-14 | Slow-receiver test: throttle the receiver's disk and check that the sender's in-flight bytes never exceed the window |
| 26 | W4-15 | Control commands for tests: `syncd peers`, `syncd partition`, `syncd heal` |
| 27 | W4-16 | `distributed/peers.py`: listen + connect with back-off, one connection per pair of peers, optional shared-secret HMAC auth |
| 27 | W4-17 | Anti-entropy: a periodic root exchange, plus a debounced ROOT broadcast after local changes |
| 27 | W4-18 | Tests: reconnect after a peer restarts; three nodes in a chain converge |
| 28 | W4-19 | Safe placement: `renameat2` with `RENAME_NOREPLACE` / `RENAME_EXCHANGE` via ctypes. Check the file that was swapped out, and undo the swap if it's not the expected one |
| 28 | W4-20 | Tests: a local edit racing a remote update is never lost |

### Week 5 — Garbage collection and crash recovery (days 29–35)

**Spec goal:** mark-and-sweep garbage collection of blocks, and automated SIGKILL tests in the middle of sync writes.

**Demo:**
1. `syncd gc` reclaims old chunks while a sync is running.
2. `bench/chaos.py` kills the receiver dozens of times mid-transfer, then proves every file is intact.

| Day | ID | What gets built |
|---|---|---|
| 29 | W5-01 | A version log in sqlite (per-file history, keeping the last 5 versions) + `syncd log PATH` |
| 29 | W5-02 | `storage/gc.py`, mark phase: from live roots and retained versions through trees → manifests → pages → chunks |
| 29 | W5-03 | Sweep phase: shard by shard with `os.scandir`, delete unmarked objects older than the grace period, report the bytes reclaimed |
| 30 | W5-04 | GC alongside active syncs: it runs in time slices, a write barrier marks objects stored during GC, and in-flight transfers pin theirs |
| 30 | W5-05 | Bloom-filter mark set (~2 bytes per object instead of ~100), with a new random seed every run; measured |
| 30 | W5-06 | `syncd gc` over the control socket + tests |
| 31 | W5-07 | `storage/verify.py` + `syncd verify [--deep]`: every object hash, every reference, and the working tree against the index |
| 31 | W5-08 | Start-up recovery: `flock` so only one daemon owns a folder, stale temp files removed, a full rescan after an unclean stop |
| 31 | W5-09 | Durability audit: sqlite `synchronous=FULL`, order objects → file → index, and a test for each crash point |
| 32 | W5-10 | `bench/chaos.py`: two daemon processes; SIGKILL the receiver at random moments, restart it, repeat |
| 32 | W5-11 | Chaos checks: zero torn files (every file hashes to a version that really existed), and `verify --deep` passes on both sides |
| 32 | W5-12 | Partition chaos: record random concurrent edits in an oracle. After healing, 100 % of them have conflict copies |
| 33 | W5-13 | Fixes from the chaos runs (buffer) |
| 33 | W5-14 | Deletes: tombstones, delete vs edit, deleting whole directories |
| 33 | W5-15 | Tests for delete propagation |
| 34 | W5-16 | File-vs-directory conflicts: the directory wins and the file becomes a conflict copy |
| 34 | W5-17 | Permission-only and mtime-only changes |
| 34 | W5-18 | Symlinks and special files are skipped with a warning; ignore-rule edge cases |
| 35 | (none) | Buffer day: catch up, re-run chaos, explanations, perf |

### Week 6 — Benchmarks, observability and polish (days 36–42)

**Spec goal:** run `./bench.sh` under a strict 64 MB cgroup/rlimit cap, measure the dedup ratio and throughput, and write the README.

**Demo:** one command, `./bench.sh`, prints all three result tables for this machine.

| Day | ID | What gets built |
|---|---|---|
| 36 | W6-01 | `metrics.py`: counters, dedup ratio, bytes saved, chunk throughput (EWMA) and peak RSS; `syncd status --json` |
| 36 | W6-02 | `net/http.py`: a tiny non-blocking HTTP server on the loop, serving `/metrics` (Prometheus text) and `/metrics.json` |
| 36 | W6-03 | Tests for the metrics and the endpoint |
| 37 | W6-04 | `bench/harness.py`: start the daemons in `systemd-run --user --scope -p MemoryMax=64M -p MemorySwapMax=0` (falling back to `setrlimit(RLIMIT_DATA)`), wait for convergence, collect metrics |
| 37 | W6-05 | `bench/workloads.py`: deterministic trees and edit scripts, written to disk (not `/tmp`, which is RAM here) |
| 37 | W6-06 | `bench.sh`: one command, a summary table, and `results.json` |
| 38 | W6-07 | Memory benchmark: a 2 GB tree under the 64 MB cap, both daemons pinned to 2 CPUs; peak RSS and MB/s |
| 38 | W6-08 | Fixes from the memory run |
| 38 | W6-09 | Final dedup benchmark: 100 MB file + 1 KB insert, CDC vs fixed |
| 39 | W6-10 | Crash and partition benchmarks in `bench.sh`, with pass/fail |
| 39 | W6-11 | Profile with cProfile and make one targeted optimization, measured before and after |
| 39 | W6-12 | Performance write-up |
| 40 | W6-13 | README: the architecture diagram, the memory and failure invariants, the measured numbers, and how to run it |
| 40 | W6-14 | CLI polish: help text, exit codes, friendly errors |
| 40 | W6-15 | Packaging: a `syncd` console script |
| 41–42 | (none) | Buffer, a final resume pass, and optionally a run across two machines on a LAN |

---

## 11. How we work

**One step = one commit.**
1. Claude implements exactly the next roadmap item, about 70–80 lines of Python with tests included.
2. Claude runs the tests and commits as `<area>: <what it does> (W1-02)`.
3. Claude stops and says what changed and what to look at.

Nothing is written ahead of the plan.

**Code words**

| You type | What happens | Saved to |
|---|---|---|
| `explain` | Claude walks through every piece of code written since the previous explanation (the first time, all of it): what each part does, why it's written that way, the OS and Python behaviour underneath, and questions to check yourself. Older explanations are never deleted | `docs/explanations/NNN-<topic>.md` |
| `perf` | Claude writes a performance analysis of the code written so far: timings measured on this machine, complexity, memory, syscalls, and the **bytecode** (`dis`) of the hot functions, including the instructions CPython 3.14 specializes them into, with notes on what each costs | `docs/perf/NNN-<topic>.md` |

**Resume tracking.** Claude checks `docs/RESUME.md` after every commit, every perf report and every change you make yourself, and updates the bullets whenever the work changes what you can truthfully claim. Numbers in bullets always come from a benchmark or perf report in this repo.

**Your own changes.** Edit anything you like, and commit it or leave it uncommitted. At the start of each request Claude checks `git status` and `git log`, and folds your changes into the tests, explanations and bullets.

**A 9-hour day,** roughly. There are three cycles of about 3 hours, one per commit:
1. Read the diff and run the tests (30–45 min).
2. `explain` and ask questions (45–60 min).
3. Experiment for about an hour: break it on purpose, change a parameter, read the man page (inotify(7), fsync(2), rename(2), epoll(7)).
4. `perf` when something is hot (30–45 min).

**A commit is done when:**
- `python -m unittest` passes
- it is about 70–80 lines
- the message names the roadmap ID
- this document and `docs/RESUME.md` are updated if the commit changed the plan or what you can claim

---

## 12. Risks

| Risk | Mitigation |
|---|---|
| Pure Python is slow at per-byte work (6–9 MB/s measured) | Vectorized rolling hash; SHA-256 and zlib run in C; only chunk-sized operations happen in Python |
| 64 MB is tight: the interpreter alone takes 19.4 MB | The §8.1 budget; streaming; credits; sqlite instead of in-memory tables; Bloom filters; memory measured every week |
| The kernel watch limit (65,536 here) | One watch per directory, sync roots are dedicated folders, and `ENOSPC` falls back to polling |
| Event storms from editors (vim's `4913` and `.swp` files, atomic saves) | Ignore patterns + debounce |
| A local edit racing a remote update | Stat-checked placement with `renameat2` (W4-19) |
| Flaky timing-dependent tests | Event-driven waits with timeouts; fixed random seeds |
| `/tmp` is RAM on this machine, and RAM is limited | Benchmark data goes in `.bench-data/` on disk (git-ignored) |
| Scope creep | Roadmap IDs. Anything new goes to §13 first |

---

## 13. Stretch goals

- TLS between peers with the stdlib `ssl` module, including a non-blocking handshake on the loop.
- `syncd restore PATH --version N` from the version log.
- Rename detection by inode, so renamed files don't even rebuild their manifests. The data itself already isn't re-sent.
- `os.sendfile` and `mmap` experiments in a perf report, including why `mmap` on files that might be truncated risks `SIGBUS`.
- A FastCDC / gear-hash chunker compared against Rabin-Karp.
- Fuzzing the frame decoder and tree decoder with random bytes.
- Expiring old tombstones.
- Two physical machines on a LAN.

---

## 14. Glossary

| Term | Meaning |
|---|---|
| CAS | Content-addressable storage: data stored under the hash of its bytes |
| CDC | Content-defined chunking: cut points chosen by the data, so an edit only disturbs nearby chunks |
| Rabin-Karp hash | A polynomial hash over a sliding window, updated in O(1) per byte |
| Manifest | The list of chunk ids (and lengths) that make up one file version |
| Merkle tree / DAG | A tree where each node's id is the hash of its children's ids; equal ids mean equal subtrees |
| Bloom filter | A bit array that answers "definitely not present" or "probably present". The counting variant also supports removal |
| Version vector | A per-file map from node to edit count, used to compare versions without clocks |
| Tombstone | A record that a file was deleted, so the deletion itself can sync |
| Credit | Permission, granted by the receiver, to send N more bytes |
| Write barrier | During GC, objects created or used are marked automatically, so the sweep can't delete them |
| `syncfs` | A Linux syscall that flushes one whole filesystem to disk |
| `renameat2` | rename with flags: `NOREPLACE` fails if the target exists; `EXCHANGE` swaps two paths atomically |
| RSS / VmHWM | Resident memory right now / its peak since the process started |
| WAL | sqlite's write-ahead log mode |
| epoll | Linux I/O readiness notification; Python's `selectors.DefaultSelector` uses it |
