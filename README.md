# syncd

syncd is a local-first, deduplicating file-sync engine for Linux, written in pure Python with only the standard library. It aims to:

- watch a folder with inotify
- split changed files into content-defined chunks
- send each peer only the chunks it lacks
- survive being killed mid-transfer
- keep both versions when two machines edit the same file offline
- do all of this inside a 64 MB RAM budget

**Status:** the design is done, and implementation starts with Week 1 (the vertical slice). The plan is in [docs/DESIGN.md](docs/DESIGN.md).

**Requirements:** Linux and Python 3.10+ (developed on 3.14). No third-party packages.
