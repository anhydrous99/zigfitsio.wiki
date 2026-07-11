<!-- zigfitsio-api-reference: tag=v0.1.5 sha=da0244d6bc346a1b777ecb55fd6ecd61b94feae4; do not edit -->

# Python low-level API

> Generated from ``zigfitsio.lowlevel.__all__`` and ``lowlevel._PROTOS``. Do not edit this page by hand.

Release: **v0.1.5**  
Source commit: [`da0244d6bc346a1b777ecb55fd6ecd61b94feae4`](https://github.com/anhydrous99/zigfitsio/tree/da0244d6bc346a1b777ecb55fd6ecd61b94feae4)

Low-level ctypes bindings for the ``zigfitsio_capi`` C ABI.

This module is an almost 1:1 mapping of ``bindings/c/zigfitsio.h``: it loads the shared library,
declares every ``zf_*`` prototype, mirrors the C structs/enum codes, and turns nonzero status
returns into a typed `FitsError`. It is numpy-free and does no high-level reshaping — that
is the job of the package's high-level API. Power users can call ``lib.zf_*`` directly.

## Module exports

<a id="py-zigfitsio-lowlevel-lib"></a>
### lib

```python
lib: ctypes.CDLL
```

Loaded native-library handle containing the runtime-bound ``zf_*`` functions.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L37)

<a id="py-zigfitsio-lowlevel-void"></a>
### VOID

```python
VOID = ctypes.c_void_p
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L40)

<a id="py-zigfitsio-lowlevel-int"></a>
### INT

```python
INT = ctypes.c_int
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L41)

<a id="py-zigfitsio-lowlevel-long"></a>
### LONG

```python
LONG = ctypes.c_long
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L42)

<a id="py-zigfitsio-lowlevel-ll"></a>
### LL

```python
LL = ctypes.c_longlong
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L43)

<a id="py-zigfitsio-lowlevel-sz"></a>
### SZ

```python
SZ = ctypes.c_size_t
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L44)

<a id="py-zigfitsio-lowlevel-flt"></a>
### FLT

```python
FLT = ctypes.c_float
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L45)

<a id="py-zigfitsio-lowlevel-dbl"></a>
### DBL

```python
DBL = ctypes.c_double
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L46)

<a id="py-zigfitsio-lowlevel-u32"></a>
### U32

```python
U32 = ctypes.c_uint32
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L47)

<a id="py-zigfitsio-lowlevel-u64"></a>
### U64

```python
U64 = ctypes.c_uint64
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L48)

<a id="py-zigfitsio-lowlevel-i64"></a>
### I64

```python
I64 = ctypes.c_int64
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L49)

<a id="py-zigfitsio-lowlevel-charp"></a>
### CHARP

```python
CHARP = ctypes.c_char_p
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L50)

<a id="py-zigfitsio-lowlevel-psz"></a>
### PSZ

```python
PSZ = ctypes.POINTER(ctypes.c_size_t)
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L51)

<a id="py-zigfitsio-lowlevel-pvoid"></a>
### PVOID

```python
PVOID = ctypes.POINTER(ctypes.c_void_p)
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L52)

<a id="py-zigfitsio-lowlevel-pint"></a>
### PINT

```python
PINT = ctypes.POINTER(ctypes.c_int)
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L53)

<a id="py-zigfitsio-lowlevel-plong"></a>
### PLONG

```python
PLONG = ctypes.POINTER(ctypes.c_long)
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L54)

<a id="py-zigfitsio-lowlevel-pll"></a>
### PLL

```python
PLL = ctypes.POINTER(ctypes.c_longlong)
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L55)

<a id="py-zigfitsio-lowlevel-pdbl"></a>
### PDBL

```python
PDBL = ctypes.POINTER(ctypes.c_double)
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L56)

<a id="py-zigfitsio-lowlevel-pu64"></a>
### PU64

```python
PU64 = ctypes.POINTER(ctypes.c_uint64)
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L57)

<a id="py-zigfitsio-lowlevel-pcharp"></a>
### PCHARP

```python
PCHARP = ctypes.POINTER(ctypes.c_char_p)
```

Public ctypes alias used by low-level function signatures.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L58)

<a id="py-zigfitsio-lowlevel-zf-uint8"></a>
### ZF_UINT8

```python
ZF_UINT8 = 1
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L61)

<a id="py-zigfitsio-lowlevel-zf-int8"></a>
### ZF_INT8

```python
ZF_INT8 = 2
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L62)

<a id="py-zigfitsio-lowlevel-zf-int16"></a>
### ZF_INT16

```python
ZF_INT16 = 3
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L63)

<a id="py-zigfitsio-lowlevel-zf-uint16"></a>
### ZF_UINT16

```python
ZF_UINT16 = 4
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L64)

<a id="py-zigfitsio-lowlevel-zf-int32"></a>
### ZF_INT32

```python
ZF_INT32 = 5
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L65)

<a id="py-zigfitsio-lowlevel-zf-uint32"></a>
### ZF_UINT32

```python
ZF_UINT32 = 6
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L66)

<a id="py-zigfitsio-lowlevel-zf-int64"></a>
### ZF_INT64

```python
ZF_INT64 = 7
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L67)

<a id="py-zigfitsio-lowlevel-zf-uint64"></a>
### ZF_UINT64

```python
ZF_UINT64 = 8
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L68)

<a id="py-zigfitsio-lowlevel-zf-float32"></a>
### ZF_FLOAT32

```python
ZF_FLOAT32 = 9
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L69)

<a id="py-zigfitsio-lowlevel-zf-float64"></a>
### ZF_FLOAT64

```python
ZF_FLOAT64 = 10
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L70)

<a id="py-zigfitsio-lowlevel-zf-bool"></a>
### ZF_BOOL

```python
ZF_BOOL = 11
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L71)

<a id="py-zigfitsio-lowlevel-zf-bit"></a>
### ZF_BIT

```python
ZF_BIT = 12
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L72)

<a id="py-zigfitsio-lowlevel-zf-string"></a>
### ZF_STRING

```python
ZF_STRING = 13
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L73)

<a id="py-zigfitsio-lowlevel-zf-complex64"></a>
### ZF_COMPLEX64

```python
ZF_COMPLEX64 = 14
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L74)

<a id="py-zigfitsio-lowlevel-zf-complex128"></a>
### ZF_COMPLEX128

```python
ZF_COMPLEX128 = 15
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L75)

<a id="py-zigfitsio-lowlevel-readonly"></a>
### READONLY

```python
READONLY = 0
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L78)

<a id="py-zigfitsio-lowlevel-readwrite"></a>
### READWRITE

```python
READWRITE = 1
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L79)

<a id="py-zigfitsio-lowlevel-create"></a>
### CREATE

```python
CREATE = 2
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L80)

<a id="py-zigfitsio-lowlevel-hdu-primary"></a>
### HDU_PRIMARY

```python
HDU_PRIMARY = 0
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L83)

<a id="py-zigfitsio-lowlevel-hdu-image"></a>
### HDU_IMAGE

```python
HDU_IMAGE = 1
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L84)

<a id="py-zigfitsio-lowlevel-hdu-ascii-table"></a>
### HDU_ASCII_TABLE

```python
HDU_ASCII_TABLE = 2
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L85)

<a id="py-zigfitsio-lowlevel-hdu-binary-table"></a>
### HDU_BINARY_TABLE

```python
HDU_BINARY_TABLE = 3
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L86)

<a id="py-zigfitsio-lowlevel-hdu-random-groups"></a>
### HDU_RANDOM_GROUPS

```python
HDU_RANDOM_GROUPS = 4
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L87)

<a id="py-zigfitsio-lowlevel-binary-tbl"></a>
### BINARY_TBL

```python
BINARY_TBL = 0
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L90)

<a id="py-zigfitsio-lowlevel-ascii-tbl"></a>
### ASCII_TBL

```python
ASCII_TBL = 1
```

Public C ABI constant.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L91)

<a id="py-zigfitsio-lowlevel-zfopenopts"></a>
### ZfOpenOpts

```python
class ZfOpenOpts(ctypes.Structure)
ZfOpenOpts()
```

Resource limits and close-time behavior accepted by the C ABI open functions.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L95)

#### Fields

<a id="py-zigfitsio-lowlevel-zfopenopts-checksum-on-close"></a>
##### ZfOpenOpts.checksum_on_close

```python
ZfOpenOpts.checksum_on_close: INT
```

<a id="py-zigfitsio-lowlevel-zfopenopts-max-header-blocks"></a>
##### ZfOpenOpts.max_header_blocks

```python
ZfOpenOpts.max_header_blocks: U32
```

<a id="py-zigfitsio-lowlevel-zfopenopts-max-hdu-count"></a>
##### ZfOpenOpts.max_hdu_count

```python
ZfOpenOpts.max_hdu_count: U32
```

<a id="py-zigfitsio-lowlevel-zfopenopts-max-naxis-product"></a>
##### ZfOpenOpts.max_naxis_product

```python
ZfOpenOpts.max_naxis_product: U64
```

<a id="py-zigfitsio-lowlevel-zfopenopts-max-heap-bytes"></a>
##### ZfOpenOpts.max_heap_bytes

```python
ZfOpenOpts.max_heap_bytes: U64
```

<a id="py-zigfitsio-lowlevel-zfopenopts-max-vla-elems"></a>
##### ZfOpenOpts.max_vla_elems

```python
ZfOpenOpts.max_vla_elems: U64
```

<a id="py-zigfitsio-lowlevel-zfopenopts-max-string-value"></a>
##### ZfOpenOpts.max_string_value

```python
ZfOpenOpts.max_string_value: U32
```

<a id="py-zigfitsio-lowlevel-zfopenopts-max-tile-bytes"></a>
##### ZfOpenOpts.max_tile_bytes

```python
ZfOpenOpts.max_tile_bytes: U64
```

<a id="py-zigfitsio-lowlevel-zfopenopts-max-open-alloc"></a>
##### ZfOpenOpts.max_open_alloc

```python
ZfOpenOpts.max_open_alloc: U64
```

<a id="py-zigfitsio-lowlevel-zfopenopts-max-matches"></a>
##### ZfOpenOpts.max_matches

```python
ZfOpenOpts.max_matches: U32
```

<a id="py-zigfitsio-lowlevel-zfscaling"></a>
### ZfScaling

```python
class ZfScaling(ctypes.Structure)
ZfScaling()
```

Image scaling values passed to low-level image reads and writes.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L112)

#### Fields

<a id="py-zigfitsio-lowlevel-zfscaling-bscale"></a>
##### ZfScaling.bscale

```python
ZfScaling.bscale: DBL
```

<a id="py-zigfitsio-lowlevel-zfscaling-bzero"></a>
##### ZfScaling.bzero

```python
ZfScaling.bzero: DBL
```

<a id="py-zigfitsio-lowlevel-zfscaling-blank"></a>
##### ZfScaling.blank

```python
ZfScaling.blank: I64
```

<a id="py-zigfitsio-lowlevel-zfscaling-has-blank"></a>
##### ZfScaling.has_blank

```python
ZfScaling.has_blank: INT
```

<a id="py-zigfitsio-lowlevel-zfscaling-raw"></a>
##### ZfScaling.raw

```python
ZfScaling.raw: INT
```

<a id="py-zigfitsio-lowlevel-zfcolinfo"></a>
### ZfColInfo

```python
class ZfColInfo(ctypes.Structure)
ZfColInfo()
```

Metadata returned for a binary or ASCII table column.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L124)

#### Fields

<a id="py-zigfitsio-lowlevel-zfcolinfo-typecode"></a>
##### ZfColInfo.typecode

```python
ZfColInfo.typecode: INT
```

<a id="py-zigfitsio-lowlevel-zfcolinfo-repeat"></a>
##### ZfColInfo.repeat

```python
ZfColInfo.repeat: I64
```

<a id="py-zigfitsio-lowlevel-zfcolinfo-width"></a>
##### ZfColInfo.width

```python
ZfColInfo.width: I64
```

<a id="py-zigfitsio-lowlevel-zfcolinfo-is-vla"></a>
##### ZfColInfo.is_vla

```python
ZfColInfo.is_vla: INT
```

<a id="py-zigfitsio-lowlevel-zfcolinfo-tform-char"></a>
##### ZfColInfo.tform_char

```python
ZfColInfo.tform_char: INT
```

<a id="py-zigfitsio-lowlevel-zfcolinfo-tscal"></a>
##### ZfColInfo.tscal

```python
ZfColInfo.tscal: DBL
```

<a id="py-zigfitsio-lowlevel-zfcolinfo-tzero"></a>
##### ZfColInfo.tzero

```python
ZfColInfo.tzero: DBL
```

<a id="py-zigfitsio-lowlevel-zfcolinfo-tnull"></a>
##### ZfColInfo.tnull

```python
ZfColInfo.tnull: I64
```

<a id="py-zigfitsio-lowlevel-zfcolinfo-has-tnull"></a>
##### ZfColInfo.has_tnull

```python
ZfColInfo.has_tnull: INT
```

<a id="py-zigfitsio-lowlevel-fitserror"></a>
### FitsError

```python
class FitsError(Exception)
FitsError(status: int, message: str = '')
```

Base class for all errors from the FITS library. Carries the CFITSIO ``status`` code.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L141)

<a id="py-zigfitsio-lowlevel-fitserror-status"></a>
#### FitsError.status

```python
FitsError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitserror-message"></a>
#### FitsError.message

```python
FitsError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-fitsioerror"></a>
### FitsIOError

```python
class FitsIOError(FitsError)
FitsIOError(status: int, message: str = '')
```

An error while opening, reading, writing, or flushing FITS storage.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L150)

<a id="py-zigfitsio-lowlevel-fitsioerror-status"></a>
#### FitsIOError.status

```python
FitsIOError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitsioerror-message"></a>
#### FitsIOError.message

```python
FitsIOError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-fitsmemoryerror"></a>
### FitsMemoryError

```python
class FitsMemoryError(FitsError, MemoryError)
FitsMemoryError(status: int, message: str = '')
```

The FITS library could not allocate the requested memory.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L154)

<a id="py-zigfitsio-lowlevel-fitsmemoryerror-status"></a>
#### FitsMemoryError.status

```python
FitsMemoryError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitsmemoryerror-message"></a>
#### FitsMemoryError.message

```python
FitsMemoryError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-fitsheadererror"></a>
### FitsHeaderError

```python
class FitsHeaderError(FitsError)
FitsHeaderError(status: int, message: str = '')
```

A FITS header or keyword is invalid.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L158)

<a id="py-zigfitsio-lowlevel-fitsheadererror-status"></a>
#### FitsHeaderError.status

```python
FitsHeaderError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitsheadererror-message"></a>
#### FitsHeaderError.message

```python
FitsHeaderError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-keywordnotfound"></a>
### KeywordNotFound

```python
class KeywordNotFound(FitsHeaderError, KeyError)
KeywordNotFound(status: int, message: str = '')
```

A header keyword does not exist (status 202). Also a ``KeyError`` for dict-like use.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L162)

<a id="py-zigfitsio-lowlevel-keywordnotfound-status"></a>
#### KeywordNotFound.status

```python
KeywordNotFound.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-keywordnotfound-message"></a>
#### KeywordNotFound.message

```python
KeywordNotFound.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-fitsstructerror"></a>
### FitsStructError

```python
class FitsStructError(FitsError)
FitsStructError(status: int, message: str = '')
```

The FITS file has an invalid HDU or data-unit structure.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L166)

<a id="py-zigfitsio-lowlevel-fitsstructerror-status"></a>
#### FitsStructError.status

```python
FitsStructError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitsstructerror-message"></a>
#### FitsStructError.message

```python
FitsStructError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-fitstableerror"></a>
### FitsTableError

```python
class FitsTableError(FitsError)
FitsTableError(status: int, message: str = '')
```

A FITS table operation or column definition is invalid.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L170)

<a id="py-zigfitsio-lowlevel-fitstableerror-status"></a>
#### FitsTableError.status

```python
FitsTableError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitstableerror-message"></a>
#### FitsTableError.message

```python
FitsTableError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-fitstypeerror"></a>
### FitsTypeError

```python
class FitsTypeError(FitsError, TypeError)
FitsTypeError(status: int, message: str = '')
```

A requested FITS or host-language datatype is unsupported.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L174)

<a id="py-zigfitsio-lowlevel-fitstypeerror-status"></a>
#### FitsTypeError.status

```python
FitsTypeError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitstypeerror-message"></a>
#### FitsTypeError.message

```python
FitsTypeError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-fitsoverflowerror"></a>
### FitsOverflowError

```python
class FitsOverflowError(FitsError)
FitsOverflowError(status: int, message: str = '')
```

A value or allocation size exceeds the supported range.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L178)

<a id="py-zigfitsio-lowlevel-fitsoverflowerror-status"></a>
#### FitsOverflowError.status

```python
FitsOverflowError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitsoverflowerror-message"></a>
#### FitsOverflowError.message

```python
FitsOverflowError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-fitscompresserror"></a>
### FitsCompressError

```python
class FitsCompressError(FitsError)
FitsCompressError(status: int, message: str = '')
```

A tile-compression or decompression operation failed.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L182)

<a id="py-zigfitsio-lowlevel-fitscompresserror-status"></a>
#### FitsCompressError.status

```python
FitsCompressError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitscompresserror-message"></a>
#### FitsCompressError.message

```python
FitsCompressError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-fitswcserror"></a>
### FitsWcsError

```python
class FitsWcsError(FitsError)
FitsWcsError(status: int, message: str = '')
```

A world-coordinate-system transform or definition is invalid.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L186)

<a id="py-zigfitsio-lowlevel-fitswcserror-status"></a>
#### FitsWcsError.status

```python
FitsWcsError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L145)

<a id="py-zigfitsio-lowlevel-fitswcserror-message"></a>
#### FitsWcsError.message

```python
FitsWcsError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L146)

<a id="py-zigfitsio-lowlevel-last-error-message"></a>
### last_error_message

```python
last_error_message() -> str
```

Read the thread-local last-error message set by the most recent failing call.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L227)

<a id="py-zigfitsio-lowlevel-check"></a>
### check

```python
check(status: int) -> int
```

Raise the mapped `FitsError` subclass if ``status`` is nonzero; else return it.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L235)

<a id="py-zigfitsio-lowlevel-version"></a>
### version

```python
version() -> str
```

The library version string.

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L361)

## Runtime-bound C ABI functions

These functions are attributes of ``zigfitsio.lowlevel.lib``. Their positional ``argN`` labels are generated because ctypes prototypes contain types but not C parameter names. Nonzero integer status returns should normally be passed to ``check``.

### Version & Errors

<a id="py-zigfitsio-lowlevel-lib-zf-version"></a>
#### lib.zf_version

```python
lib.zf_version() -> CHARP
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L248)

<a id="py-zigfitsio-lowlevel-lib-zf-last-status"></a>
#### lib.zf_last_status

```python
lib.zf_last_status() -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L249)

<a id="py-zigfitsio-lowlevel-lib-zf-errmsg"></a>
#### lib.zf_errmsg

```python
lib.zf_errmsg(arg0: CHARP, arg1: SZ, arg2: PSZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L250)

<a id="py-zigfitsio-lowlevel-lib-zf-last-keyword"></a>
#### lib.zf_last_keyword

```python
lib.zf_last_keyword(arg0: CHARP, arg1: SZ, arg2: PSZ) -> None
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L251)

<a id="py-zigfitsio-lowlevel-lib-zf-last-byte-offset"></a>
#### lib.zf_last_byte_offset

```python
lib.zf_last_byte_offset() -> I64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L252)

<a id="py-zigfitsio-lowlevel-lib-zf-last-hdu-index"></a>
#### lib.zf_last_hdu_index

```python
lib.zf_last_hdu_index() -> I64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L253)

<a id="py-zigfitsio-lowlevel-lib-zf-free"></a>
#### lib.zf_free

```python
lib.zf_free(arg0: VOID, arg1: SZ) -> None
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L254)

### Lifecycle

<a id="py-zigfitsio-lowlevel-lib-zf-open-file"></a>
#### lib.zf_open_file

```python
lib.zf_open_file(arg0: CHARP, arg1: SZ, arg2: INT, arg3: VOID, arg4: PVOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L256)

<a id="py-zigfitsio-lowlevel-lib-zf-create-file"></a>
#### lib.zf_create_file

```python
lib.zf_create_file(arg0: CHARP, arg1: SZ, arg2: VOID, arg3: PVOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L257)

<a id="py-zigfitsio-lowlevel-lib-zf-open-memory"></a>
#### lib.zf_open_memory

```python
lib.zf_open_memory(arg0: CHARP, arg1: SZ, arg2: INT, arg3: VOID, arg4: PVOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L258)

<a id="py-zigfitsio-lowlevel-lib-zf-create-memory"></a>
#### lib.zf_create_memory

```python
lib.zf_create_memory(arg0: VOID, arg1: PVOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L259)

<a id="py-zigfitsio-lowlevel-lib-zf-open-gzip"></a>
#### lib.zf_open_gzip

```python
lib.zf_open_gzip(arg0: CHARP, arg1: SZ, arg2: VOID, arg3: PVOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L260)

<a id="py-zigfitsio-lowlevel-lib-zf-flush"></a>
#### lib.zf_flush

```python
lib.zf_flush(arg0: VOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L261)

<a id="py-zigfitsio-lowlevel-lib-zf-save-gzip"></a>
#### lib.zf_save_gzip

```python
lib.zf_save_gzip(arg0: VOID, arg1: CHARP, arg2: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L262)

<a id="py-zigfitsio-lowlevel-lib-zf-data-size"></a>
#### lib.zf_data_size

```python
lib.zf_data_size(arg0: VOID, arg1: PU64) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L263)

<a id="py-zigfitsio-lowlevel-lib-zf-read-bytes"></a>
#### lib.zf_read_bytes

```python
lib.zf_read_bytes(arg0: VOID, arg1: U64, arg2: CHARP, arg3: SZ, arg4: PSZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L264)

<a id="py-zigfitsio-lowlevel-lib-zf-close"></a>
#### lib.zf_close

```python
lib.zf_close(arg0: VOID) -> None
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L265)

### Navigation

<a id="py-zigfitsio-lowlevel-lib-zf-hdu-count"></a>
#### lib.zf_hdu_count

```python
lib.zf_hdu_count(arg0: VOID, arg1: PLONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L267)

<a id="py-zigfitsio-lowlevel-lib-zf-select"></a>
#### lib.zf_select

```python
lib.zf_select(arg0: VOID, arg1: LONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L268)

<a id="py-zigfitsio-lowlevel-lib-zf-move"></a>
#### lib.zf_move

```python
lib.zf_move(arg0: VOID, arg1: LONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L269)

<a id="py-zigfitsio-lowlevel-lib-zf-select-by-name"></a>
#### lib.zf_select_by_name

```python
lib.zf_select_by_name(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: LONG, arg4: INT) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L270)

<a id="py-zigfitsio-lowlevel-lib-zf-current-hdu"></a>
#### lib.zf_current_hdu

```python
lib.zf_current_hdu(arg0: VOID, arg1: PLONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L271)

<a id="py-zigfitsio-lowlevel-lib-zf-hdu-type"></a>
#### lib.zf_hdu_type

```python
lib.zf_hdu_type(arg0: VOID, arg1: PINT) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L272)

<a id="py-zigfitsio-lowlevel-lib-zf-img-param"></a>
#### lib.zf_img_param

```python
lib.zf_img_param(arg0: VOID, arg1: PINT, arg2: PINT, arg3: PLONG, arg4: INT, arg5: PINT) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L273)

### Images

<a id="py-zigfitsio-lowlevel-lib-zf-create-img"></a>
#### lib.zf_create_img

```python
lib.zf_create_img(arg0: VOID, arg1: INT, arg2: INT, arg3: PLONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L275)

<a id="py-zigfitsio-lowlevel-lib-zf-resize-img"></a>
#### lib.zf_resize_img

```python
lib.zf_resize_img(arg0: VOID, arg1: INT, arg2: INT, arg3: PLONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L276)

<a id="py-zigfitsio-lowlevel-lib-zf-read-img"></a>
#### lib.zf_read_img

```python
lib.zf_read_img(arg0: VOID, arg1: INT, arg2: LL, arg3: LL, arg4: VOID, arg5: VOID, arg6: VOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L277)

<a id="py-zigfitsio-lowlevel-lib-zf-write-img"></a>
#### lib.zf_write_img

```python
lib.zf_write_img(arg0: VOID, arg1: INT, arg2: LL, arg3: LL, arg4: VOID, arg5: VOID, arg6: VOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L278)

<a id="py-zigfitsio-lowlevel-lib-zf-read-subset"></a>
#### lib.zf_read_subset

```python
lib.zf_read_subset(arg0: VOID, arg1: INT, arg2: INT, arg3: PLONG, arg4: PLONG, arg5: PLONG, arg6: LL, arg7: VOID, arg8: VOID, arg9: VOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L279)

<a id="py-zigfitsio-lowlevel-lib-zf-write-subset"></a>
#### lib.zf_write_subset

```python
lib.zf_write_subset(arg0: VOID, arg1: INT, arg2: INT, arg3: PLONG, arg4: PLONG, arg5: PLONG, arg6: LL, arg7: VOID, arg8: VOID, arg9: VOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L280)

### Header

<a id="py-zigfitsio-lowlevel-lib-zf-card-count"></a>
#### lib.zf_card_count

```python
lib.zf_card_count(arg0: VOID, arg1: PLONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L282)

<a id="py-zigfitsio-lowlevel-lib-zf-read-card"></a>
#### lib.zf_read_card

```python
lib.zf_read_card(arg0: VOID, arg1: LONG, arg2: CHARP) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L283)

<a id="py-zigfitsio-lowlevel-lib-zf-key-exists"></a>
#### lib.zf_key_exists

```python
lib.zf_key_exists(arg0: VOID, arg1: CHARP, arg2: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L284)

<a id="py-zigfitsio-lowlevel-lib-zf-read-key-lng"></a>
#### lib.zf_read_key_lng

```python
lib.zf_read_key_lng(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: PLL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L285)

<a id="py-zigfitsio-lowlevel-lib-zf-read-key-dbl"></a>
#### lib.zf_read_key_dbl

```python
lib.zf_read_key_dbl(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: PDBL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L286)

<a id="py-zigfitsio-lowlevel-lib-zf-read-key-log"></a>
#### lib.zf_read_key_log

```python
lib.zf_read_key_log(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: PINT) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L287)

<a id="py-zigfitsio-lowlevel-lib-zf-read-key-str"></a>
#### lib.zf_read_key_str

```python
lib.zf_read_key_str(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: CHARP, arg4: SZ, arg5: PSZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L288)

<a id="py-zigfitsio-lowlevel-lib-zf-read-key-longstr"></a>
#### lib.zf_read_key_longstr

```python
lib.zf_read_key_longstr(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: PVOID, arg4: PSZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L289)

<a id="py-zigfitsio-lowlevel-lib-zf-key-comment"></a>
#### lib.zf_key_comment

```python
lib.zf_key_comment(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: CHARP, arg4: SZ, arg5: PSZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L290)

<a id="py-zigfitsio-lowlevel-lib-zf-write-key-lng"></a>
#### lib.zf_write_key_lng

```python
lib.zf_write_key_lng(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: LL, arg4: CHARP, arg5: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L291)

<a id="py-zigfitsio-lowlevel-lib-zf-write-key-dbl"></a>
#### lib.zf_write_key_dbl

```python
lib.zf_write_key_dbl(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: DBL, arg4: CHARP, arg5: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L292)

<a id="py-zigfitsio-lowlevel-lib-zf-write-key-log"></a>
#### lib.zf_write_key_log

```python
lib.zf_write_key_log(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: INT, arg4: CHARP, arg5: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L293)

<a id="py-zigfitsio-lowlevel-lib-zf-write-key-str"></a>
#### lib.zf_write_key_str

```python
lib.zf_write_key_str(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: CHARP, arg4: SZ, arg5: CHARP, arg6: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L294)

<a id="py-zigfitsio-lowlevel-lib-zf-write-key-longstr"></a>
#### lib.zf_write_key_longstr

```python
lib.zf_write_key_longstr(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: CHARP, arg4: SZ, arg5: CHARP, arg6: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L295)

<a id="py-zigfitsio-lowlevel-lib-zf-write-key-undef"></a>
#### lib.zf_write_key_undef

```python
lib.zf_write_key_undef(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: CHARP, arg4: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L296)

<a id="py-zigfitsio-lowlevel-lib-zf-delete-key"></a>
#### lib.zf_delete_key

```python
lib.zf_delete_key(arg0: VOID, arg1: CHARP, arg2: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L297)

<a id="py-zigfitsio-lowlevel-lib-zf-rename-key"></a>
#### lib.zf_rename_key

```python
lib.zf_rename_key(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: CHARP, arg4: SZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L298)

<a id="py-zigfitsio-lowlevel-lib-zf-write-record"></a>
#### lib.zf_write_record

```python
lib.zf_write_record(arg0: VOID, arg1: CHARP) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L299)

<a id="py-zigfitsio-lowlevel-lib-zf-insert-record"></a>
#### lib.zf_insert_record

```python
lib.zf_insert_record(arg0: VOID, arg1: LONG, arg2: CHARP) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L300)

### Hdu Management

<a id="py-zigfitsio-lowlevel-lib-zf-delete-hdu"></a>
#### lib.zf_delete_hdu

```python
lib.zf_delete_hdu(arg0: VOID, arg1: LONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L302)

<a id="py-zigfitsio-lowlevel-lib-zf-copy-hdu"></a>
#### lib.zf_copy_hdu

```python
lib.zf_copy_hdu(arg0: VOID, arg1: LONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L303)

### Tables

<a id="py-zigfitsio-lowlevel-lib-zf-create-tbl"></a>
#### lib.zf_create_tbl

```python
lib.zf_create_tbl(arg0: VOID, arg1: INT, arg2: LL, arg3: INT, arg4: PCHARP, arg5: PCHARP, arg6: PCHARP, arg7: CHARP) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L305)

<a id="py-zigfitsio-lowlevel-lib-zf-create-tbl-heap"></a>
#### lib.zf_create_tbl_heap

```python
lib.zf_create_tbl_heap(arg0: VOID, arg1: INT, arg2: LL, arg3: INT, arg4: PCHARP, arg5: PCHARP, arg6: PCHARP, arg7: CHARP, arg8: LL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L306)

<a id="py-zigfitsio-lowlevel-lib-zf-table-open"></a>
#### lib.zf_table_open

```python
lib.zf_table_open(arg0: VOID, arg1: PVOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L307)

<a id="py-zigfitsio-lowlevel-lib-zf-table-close"></a>
#### lib.zf_table_close

```python
lib.zf_table_close(arg0: VOID) -> None
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L308)

<a id="py-zigfitsio-lowlevel-lib-zf-table-nrows"></a>
#### lib.zf_table_nrows

```python
lib.zf_table_nrows(arg0: VOID, arg1: PLL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L309)

<a id="py-zigfitsio-lowlevel-lib-zf-table-ncols"></a>
#### lib.zf_table_ncols

```python
lib.zf_table_ncols(arg0: VOID, arg1: PINT) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L310)

<a id="py-zigfitsio-lowlevel-lib-zf-table-colnum"></a>
#### lib.zf_table_colnum

```python
lib.zf_table_colnum(arg0: VOID, arg1: CHARP, arg2: SZ, arg3: PINT) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L311)

<a id="py-zigfitsio-lowlevel-lib-zf-table-col-info"></a>
#### lib.zf_table_col_info

```python
lib.zf_table_col_info(arg0: VOID, arg1: INT, arg2: ctypes.POINTER(ZfColInfo)) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L312)

<a id="py-zigfitsio-lowlevel-lib-zf-table-col-name"></a>
#### lib.zf_table_col_name

```python
lib.zf_table_col_name(arg0: VOID, arg1: INT, arg2: CHARP, arg3: SZ, arg4: PSZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L313)

<a id="py-zigfitsio-lowlevel-lib-zf-table-col-unit"></a>
#### lib.zf_table_col_unit

```python
lib.zf_table_col_unit(arg0: VOID, arg1: INT, arg2: CHARP, arg3: SZ, arg4: PSZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L314)

<a id="py-zigfitsio-lowlevel-lib-zf-read-col"></a>
#### lib.zf_read_col

```python
lib.zf_read_col(arg0: VOID, arg1: INT, arg2: INT, arg3: LL, arg4: LL, arg5: VOID, arg6: VOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L315)

<a id="py-zigfitsio-lowlevel-lib-zf-write-col"></a>
#### lib.zf_write_col

```python
lib.zf_write_col(arg0: VOID, arg1: INT, arg2: INT, arg3: LL, arg4: LL, arg5: VOID, arg6: VOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L316)

<a id="py-zigfitsio-lowlevel-lib-zf-read-col-str"></a>
#### lib.zf_read_col_str

```python
lib.zf_read_col_str(arg0: VOID, arg1: INT, arg2: LL, arg3: LL, arg4: LL, arg5: LL, arg6: CHARP) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L317)

<a id="py-zigfitsio-lowlevel-lib-zf-write-col-str"></a>
#### lib.zf_write_col_str

```python
lib.zf_write_col_str(arg0: VOID, arg1: INT, arg2: LL, arg3: LL, arg4: LL, arg5: LL, arg6: CHARP) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L318)

<a id="py-zigfitsio-lowlevel-lib-zf-append-rows"></a>
#### lib.zf_append_rows

```python
lib.zf_append_rows(arg0: VOID, arg1: LL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L319)

<a id="py-zigfitsio-lowlevel-lib-zf-insert-rows"></a>
#### lib.zf_insert_rows

```python
lib.zf_insert_rows(arg0: VOID, arg1: LL, arg2: LL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L320)

<a id="py-zigfitsio-lowlevel-lib-zf-delete-rows"></a>
#### lib.zf_delete_rows

```python
lib.zf_delete_rows(arg0: VOID, arg1: LL, arg2: LL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L321)

<a id="py-zigfitsio-lowlevel-lib-zf-insert-col"></a>
#### lib.zf_insert_col

```python
lib.zf_insert_col(arg0: VOID, arg1: INT, arg2: CHARP, arg3: CHARP) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L322)

<a id="py-zigfitsio-lowlevel-lib-zf-delete-col"></a>
#### lib.zf_delete_col

```python
lib.zf_delete_col(arg0: VOID, arg1: INT) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L323)

### Vla

<a id="py-zigfitsio-lowlevel-lib-zf-read-descript"></a>
#### lib.zf_read_descript

```python
lib.zf_read_descript(arg0: VOID, arg1: INT, arg2: LL, arg3: PLL, arg4: PLL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L325)

<a id="py-zigfitsio-lowlevel-lib-zf-read-col-vla"></a>
#### lib.zf_read_col_vla

```python
lib.zf_read_col_vla(arg0: VOID, arg1: INT, arg2: INT, arg3: LL, arg4: LL, arg5: VOID, arg6: PLL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L326)

<a id="py-zigfitsio-lowlevel-lib-zf-write-col-vla"></a>
#### lib.zf_write_col_vla

```python
lib.zf_write_col_vla(arg0: VOID, arg1: INT, arg2: INT, arg3: LL, arg4: VOID, arg5: LL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L327)

<a id="py-zigfitsio-lowlevel-lib-zf-read-col-vla-layout"></a>
#### lib.zf_read_col_vla_layout

```python
lib.zf_read_col_vla_layout(arg0: VOID, arg1: INT, arg2: LL, arg3: LL, arg4: PU64, arg5: SZ, arg6: PU64) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L328)

<a id="py-zigfitsio-lowlevel-lib-zf-read-col-vla-packed"></a>
#### lib.zf_read_col_vla_packed

```python
lib.zf_read_col_vla_packed(arg0: VOID, arg1: INT, arg2: INT, arg3: LL, arg4: LL, arg5: VOID, arg6: U64) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L329)

<a id="py-zigfitsio-lowlevel-lib-zf-write-col-vla-packed"></a>
#### lib.zf_write_col_vla_packed

```python
lib.zf_write_col_vla_packed(arg0: VOID, arg1: INT, arg2: INT, arg3: LL, arg4: LL, arg5: PU64, arg6: SZ, arg7: VOID, arg8: U64) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L330)

### Integrity

<a id="py-zigfitsio-lowlevel-lib-zf-write-chksum"></a>
#### lib.zf_write_chksum

```python
lib.zf_write_chksum(arg0: VOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L332)

<a id="py-zigfitsio-lowlevel-lib-zf-update-chksum-all"></a>
#### lib.zf_update_chksum_all

```python
lib.zf_update_chksum_all(arg0: VOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L333)

<a id="py-zigfitsio-lowlevel-lib-zf-verify-chksum"></a>
#### lib.zf_verify_chksum

```python
lib.zf_verify_chksum(arg0: VOID, arg1: PINT, arg2: PINT) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L334)

<a id="py-zigfitsio-lowlevel-lib-zf-datasum"></a>
#### lib.zf_datasum

```python
lib.zf_datasum(arg0: VOID, arg1: PU64) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L335)

### Validation

<a id="py-zigfitsio-lowlevel-lib-zf-validate"></a>
#### lib.zf_validate

```python
lib.zf_validate(arg0: VOID, arg1: PVOID) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L337)

<a id="py-zigfitsio-lowlevel-lib-zf-findings-count"></a>
#### lib.zf_findings_count

```python
lib.zf_findings_count(arg0: VOID, arg1: PLONG) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L338)

<a id="py-zigfitsio-lowlevel-lib-zf-findings-get"></a>
#### lib.zf_findings_get

```python
lib.zf_findings_get(arg0: VOID, arg1: LONG, arg2: PINT, arg3: PINT, arg4: CHARP, arg5: SZ, arg6: PSZ, arg7: CHARP, arg8: SZ, arg9: PSZ) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L339)

<a id="py-zigfitsio-lowlevel-lib-zf-findings-free"></a>
#### lib.zf_findings_free

```python
lib.zf_findings_free(arg0: VOID) -> None
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L340)

### Wcs

<a id="py-zigfitsio-lowlevel-lib-zf-wcs-pix2world"></a>
#### lib.zf_wcs_pix2world

```python
lib.zf_wcs_pix2world(arg0: VOID, arg1: INT, arg2: DBL, arg3: DBL, arg4: PDBL, arg5: PDBL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L342)

<a id="py-zigfitsio-lowlevel-lib-zf-wcs-world2pix"></a>
#### lib.zf_wcs_world2pix

```python
lib.zf_wcs_world2pix(arg0: VOID, arg1: INT, arg2: DBL, arg3: DBL, arg4: PDBL, arg5: PDBL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L343)

### Compression

<a id="py-zigfitsio-lowlevel-lib-zf-write-compressed"></a>
#### lib.zf_write_compressed

```python
lib.zf_write_compressed(arg0: VOID, arg1: INT, arg2: INT, arg3: INT, arg4: PLONG, arg5: PLONG, arg6: CHARP, arg7: CHARP, arg8: LL, arg9: VOID, arg10: LL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L345)

<a id="py-zigfitsio-lowlevel-lib-zf-write-compressed2"></a>
#### lib.zf_write_compressed2

```python
lib.zf_write_compressed2(arg0: VOID, arg1: INT, arg2: INT, arg3: INT, arg4: PLONG, arg5: PLONG, arg6: CHARP, arg7: CHARP, arg8: LL, arg9: FLT, arg10: INT, arg11: VOID, arg12: LL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L346)

<a id="py-zigfitsio-lowlevel-lib-zf-write-compressed3"></a>
#### lib.zf_write_compressed3

```python
lib.zf_write_compressed3(arg0: VOID, arg1: INT, arg2: INT, arg3: INT, arg4: PLONG, arg5: PLONG, arg6: CHARP, arg7: CHARP, arg8: LL, arg9: FLT, arg10: INT, arg11: FLT, arg12: INT, arg13: VOID, arg14: LL) -> INT
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/da0244d6bc346a1b777ecb55fd6ecd61b94feae4/bindings/python/src/zigfitsio/lowlevel.py#L347)

---

Generated for v0.1.5 from `da0244d6bc346a1b777ecb55fd6ecd61b94feae4`.
