# pur-ctf

Persistently-Unknown-Ranks Capture-The-Flag was inspired by Stratego and happens on a 8x8 board, so that the computer can utilize efficient bitboards for maximum playing-strength.
100% written in Rust (v1.87), developed & tested under Linux Mint.

Includes a GUI with essential features, plus a linux-binary and a windows-executable.
During play, the engine only uses information which it realistically (and fairly) can obtain during gameplay, so it never cheats.
The GUI contains a Help page, which can be accessed with [F1] or the "Help"-button in the top-right of the app window.

Have fun!

--

Updated -> R2:
- added Barrage mode (8 pieces per side), including Ironman & HoF
- added Skirmish mode (16 pieces per side), including Ironman & HoF

Updated -> R3:
- improved the engine

Updated -> R4:
- added RankDiscovery-modes for all 3 army-sizes (plus their Ironman modes & HoF) [this one plays like classic Stratego]
- added transposition tables
- added a multi-threaded engine for the RD-modes  (by default, only 1 thread is used)
- added 2 new buttons: "Stats" and "NewBest" (information shown, when hovering over it)

Updated -> R5:
- fixed bug in engine
- also this: {
## What's New — Performance & Engine Architecture Update

### Core Bitboard & Search Engine Overhaul
- **Lake-Aware Fancy Magic Bitboards (Scouts):** Replaced ray-marching loops with branchless $O(1)$ multiply-shift Magic Bitboards for Scout movement and attacks. Because it uses 64-bit multiply-shift rather than `PEXT`, it runs at full speed on *all* 64-bit CPUs (including older non-BMI2 hardware).
- **Precomputed Constant Lookup Tables:** Added L1-cache-resident `ORTHO_STEP`, `MDIST`, and Flag proximity ring tables (`DIST_LE2` / `DIST_LE3`) to replace runtime coordinate arithmetic.
- **Zero-Allocation Search Tree:** Replaced per-node heap-allocated move vectors and full sorts with a fixed-capacity stack `MoveList` and lazy incremental move picking—eliminating heap allocations inside the search tree.
- **1-Cache-Line Board & In-Place `make_move` / `unmake_move`:** Compacted the search board to 1 byte per square (64 bytes = a single CPU cache line) paired with per-rank `u64` bitboards (`by_rank`) and lightweight reversible undo structs, eliminating full-position cloning at every node.
- **Bitboard-Parallel Evaluation:** Rewrote static evaluation to compute army advancement, chokepoint control, mobility, Flag shelter integrity, and Flag danger rings directly via parallel bitboard operations and `POPCNT`.
- **Full Search Parity for PUR-Mode (`PUR-24`, `PUR-16`, `PUR-8`):** Upgraded the PUR-mode engine to the same tournament-grade search stack as RD-mode—adding Transposition Tables (`ttSize` from `0` to `128 GiB`), Principal Variation Search (PVS), Quiescence Search, Null-Move Pruning, Late Move Reductions (LMR), Killer Moves, and the History Heuristic.

### Build Profiles & Cross-Platform Distribution
Added tailored build configurations in `Cargo.toml` and `.cargo/config.toml` for three workflows:
- **Fast local test builds (Linux):** `cargo run` — compiles code edits rapidly while keeping GUI dependencies optimized.
- **Maximum-performance native Linux build:** `cargo build --release` — enables `opt-level = 3`, fat LTO, `codegen-units = 1`, binary stripping, and `target-cpu=native` (automatically leveraging `POPCNT`, `BMI1`/`BMI2`, and `AVX2` on the host CPU).
- **Universal compatible Windows build (no BMI2):** `cargo win` — cross-compiles a maximally optimized (`opt-level = 3`, fat LTO) 64-bit Windows `.exe` targeting baseline x86-64 so it runs safely on older Windows PCs without `Illegal Instruction` crashes.
}
- fixed a bug in the Redo-process
