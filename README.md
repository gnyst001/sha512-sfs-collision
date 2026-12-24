# Semi-Free-Start Collisions for Reduced-Round SHA-512

This repository contains verified semi-free-start (SFS) colliding message pairs for reduced-round **SHA-512** at **41 rounds**.

In each case, starting from a common 512-bit chaining value `CV`, two distinct 128-byte message blocks `M` and `M'` produce the same full 512-bit compression output with standard message expansion, round constants, and eight-word feed-forward. Their digests also remain equal after standard SHA-512 length padding.

## Contents

- [`41/`](41/) — **41-Round SHA-512** (rounds `0–40`): [`41/README.md`](41/README.md) and [`41/collision_table.png`](41/collision_table.png)

## 41-Round SHA-512 Semi-Free-Start Collision

![A semi-free-start colliding message pair for 41-round SHA-512](41/collision_table.png)
