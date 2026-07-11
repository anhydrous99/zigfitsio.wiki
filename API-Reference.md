<!-- zigfitsio-api-reference: tag=v0.1.5 sha=da0244d6bc346a1b777ecb55fd6ecd61b94feae4; do not edit -->

# API reference policy

> Generated from [`v0.1.5`](https://github.com/anhydrous99/zigfitsio/releases/tag/v0.1.5) at commit [`da0244d6bc346a1b777ecb55fd6ecd61b94feae4`](https://github.com/anhydrous99/zigfitsio/tree/da0244d6bc346a1b777ecb55fd6ecd61b94feae4). Do not edit this page manually.

The reference is generated from consumer-visible entry points, rather than every source file:

- **Zig:** declarations reachable from `src/root.zig`.
- **Python:** `zigfitsio.__all__`, its public class members, and the explicit `zigfitsio.lowlevel` contract.
- **TypeScript:** the `zigfitsio` and `zigfitsio/lowlevel` package entry points.

The Python and TypeScript low-level pages also enumerate every runtime `zf_*` ABI prototype and are checked against `bindings/c/zigfitsio.h`.
