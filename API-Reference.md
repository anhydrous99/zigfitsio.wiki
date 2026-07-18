<!-- zigfitsio-api-reference: tag=v0.1.6 sha=b2b9158dc8de16be3d8ff0d10f016ae3b02fae74; do not edit -->

# API reference policy

> Generated from [`v0.1.6`](https://github.com/anhydrous99/zigfitsio/releases/tag/v0.1.6) at commit [`b2b9158dc8de16be3d8ff0d10f016ae3b02fae74`](https://github.com/anhydrous99/zigfitsio/tree/b2b9158dc8de16be3d8ff0d10f016ae3b02fae74). Do not edit this page manually.

The reference is generated from consumer-visible entry points, rather than every source file:

- **Zig:** declarations reachable from `src/root.zig`.
- **Python:** `zigfitsio.__all__`, its public class members, and the explicit `zigfitsio.lowlevel` contract.
- **TypeScript:** the `zigfitsio` and `zigfitsio/lowlevel` package entry points.

The Python and TypeScript low-level pages also enumerate every runtime `zf_*` ABI prototype and are checked against `bindings/c/zigfitsio.h`.
