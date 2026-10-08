<!-- zigfitsio-api-reference: tag=v0.2.0 sha=adb3d10bbf8f152634d91db99e66fa14b8cc149a; do not edit -->

# API reference policy

> Generated from [`v0.2.0`](https://github.com/anhydrous99/zigfitsio/releases/tag/v0.2.0) at commit [`adb3d10bbf8f152634d91db99e66fa14b8cc149a`](https://github.com/anhydrous99/zigfitsio/tree/adb3d10bbf8f152634d91db99e66fa14b8cc149a). Do not edit this page manually.

The reference is generated from consumer-visible entry points, rather than every source file:

- **Zig:** declarations reachable from `src/root.zig`.
- **Python:** `zigfitsio.__all__`, its public class members, and the explicit `zigfitsio.lowlevel` contract.
- **TypeScript:** the `zigfitsio` and `zigfitsio/lowlevel` package entry points.

The Python and TypeScript low-level pages also enumerate every runtime `zf_*` ABI prototype and are checked against `bindings/c/zigfitsio.h`.
