<!-- zigfitsio-api-reference: tag=v0.2.0 sha=adb3d10bbf8f152634d91db99e66fa14b8cc149a; do not edit -->

# Zig API Reference

> Generated from `src/root.zig`; do not edit this page by hand.

- Release: `v0.2.0`
- Commit: `adb3d10bbf8f152634d91db99e66fa14b8cc149a`
- Public boundary: `src/root.zig`

Only declarations reachable through the consumer import are listed. Source links are pinned to the release commit.

## `errors`

The library's typed error sets and `Error` union plus mapping helpers (FR-ERR-1/2).

```zig
pub const errors = @import("errors.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L11)

### `errors.IoError`

Low-level byte source/sink and block-structure failures (§8).

```zig
pub const IoError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L11)

#### `errors.IoError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `errors.IoError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `errors.IoError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `errors.IoError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `errors.IoError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `errors.IoError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `errors.IoError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `errors.IoError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

### `errors.HeaderError`

Header/card syntax failures (§9).

```zig
pub const HeaderError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L23)

#### `errors.HeaderError.NonAsciiInHeader`

_Error member._

```zig
error.NonAsciiInHeader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L24)

#### `errors.HeaderError.BadKeywordName`

_Error member._

```zig
error.BadKeywordName
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L25)

#### `errors.HeaderError.BadValueSyntax`

_Error member._

```zig
error.BadValueSyntax
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L26)

#### `errors.HeaderError.UnterminatedString`

_Error member._

```zig
error.UnterminatedString
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L27)

#### `errors.HeaderError.MissingEnd`

_Error member._

```zig
error.MissingEnd
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L28)

#### `errors.HeaderError.BadContinue`

_Error member._

```zig
error.BadContinue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L29)

#### `errors.HeaderError.CardOverflow`

_Error member._

```zig
error.CardOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L30)

### `errors.HeaderEditError`

Logical snapshot/edit transaction failures. These are kept separate from physical card
syntax so callers can distinguish a rejected staged operation from malformed FITS bytes.

```zig
pub const HeaderEditError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L35)

#### `errors.HeaderEditError.StructuralKeyword`

_Error member._

```zig
error.StructuralKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L36)

#### `errors.HeaderEditError.InvalidHeaderOperation`

_Error member._

```zig
error.InvalidHeaderOperation
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L37)

#### `errors.HeaderEditError.TransactionConflict`

_Error member._

```zig
error.TransactionConflict
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L38)

#### `errors.HeaderEditError.BufferTooSmall`

_Error member._

```zig
error.BufferTooSmall
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L39)

### `errors.ValueError`

Keyword value lookup/typing failures (§9.2). The three-way null/empty/undefined
distinction of FR-HDR-3 surfaces here: an absent keyword is `KeywordNotFound`; a present
indicator with a blank value field is `ValueUndefined`.

```zig
pub const ValueError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L45)

#### `errors.ValueError.WrongValueType`

_Error member._

```zig
error.WrongValueType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L46)

#### `errors.ValueError.ValueUndefined`

_Error member._

```zig
error.ValueUndefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L47)

#### `errors.ValueError.KeywordNotFound`

_Error member._

```zig
error.KeywordNotFound
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L48)

### `errors.StructError`

HDU structural failures: mandatory keyword presence/order/type, bad geometry (§10).

```zig
pub const StructError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L52)

#### `errors.StructError.MissingRequiredKeyword`

_Error member._

```zig
error.MissingRequiredKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L53)

#### `errors.StructError.KeywordOrder`

_Error member._

```zig
error.KeywordOrder
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L54)

#### `errors.StructError.BadBitpix`

_Error member._

```zig
error.BadBitpix
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L55)

#### `errors.StructError.BadNaxis`

_Error member._

```zig
error.BadNaxis
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L56)

#### `errors.StructError.BadDimensions`

_Error member._

```zig
error.BadDimensions
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L57)

#### `errors.StructError.WrongHduType`

_Error member._

```zig
error.WrongHduType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L58)

#### `errors.StructError.BadExtension`

_Error member._

```zig
error.BadExtension
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L59)

### `errors.TableError`

Table and column failures, including the VLA heap (§12–§14).

```zig
pub const TableError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L63)

#### `errors.TableError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `errors.TableError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `errors.TableError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `errors.TableError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `errors.TableError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `errors.TableError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `errors.TableError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `errors.TableError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `errors.TableError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

### `errors.ConvError`

Numeric-conversion failures, per the single conversion policy (§6, FR-CONV-1/2).

```zig
pub const ConvError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L76)

#### `errors.ConvError.Overflow`

_Error member._

```zig
error.Overflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L77)

#### `errors.ConvError.PrecisionLoss`

_Error member._

```zig
error.PrecisionLoss
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L78)

#### `errors.ConvError.NotRepresentable`

_Error member._

```zig
error.NotRepresentable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L79)

#### `errors.ConvError.NanToInt`

_Error member._

```zig
error.NanToInt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L80)

### `errors.ChecksumError`

Checksum verification mismatches (§16, FR-SUM-2).

```zig
pub const ChecksumError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L84)

#### `errors.ChecksumError.ChecksumMismatch`

_Error member._

```zig
error.ChecksumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L85)

#### `errors.ChecksumError.DatasumMismatch`

_Error member._

```zig
error.DatasumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L86)

### `errors.CompressError`

Tiled-compression failures (§17). An unimplemented codec is `UnsupportedCodec`, never a
silent mis-read (NFR-INTEROP-1).

```zig
pub const CompressError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L91)

#### `errors.CompressError.UnsupportedCodec`

_Error member._

```zig
error.UnsupportedCodec
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L92)

#### `errors.CompressError.CorruptTile`

_Error member._

```zig
error.CorruptTile
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L93)

#### `errors.CompressError.BadTiling`

_Error member._

```zig
error.BadTiling
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L94)

#### `errors.CompressError.DataConstraintViolated`

_Error member._

```zig
error.DataConstraintViolated
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L95)

### `errors.WcsError`

World-coordinate-system failures (§18).

```zig
pub const WcsError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L99)

#### `errors.WcsError.BadWcs`

_Error member._

```zig
error.BadWcs
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L100)

#### `errors.WcsError.UnsupportedProjection`

_Error member._

```zig
error.UnsupportedProjection
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L101)

#### `errors.WcsError.NonInvertible`

_Error member._

```zig
error.NonInvertible
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L102)

### `errors.LimitError`

Resource-limit guard failures (§7.2, NFR-SAFE-1). A declared size exceeded the
configured `Limits` or the actual stream length, or checked arithmetic overflowed.

```zig
pub const LimitError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

#### `errors.LimitError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `errors.Error`

The umbrella set, for callers who want one catch-all. Library functions still declare
the narrowest set they actually produce (FR-ERR-1).

```zig
pub const Error = IoError || HeaderError || HeaderEditError || ValueError || StructError || TableError ||
    ConvError || ChecksumError || CompressError || WcsError || LimitError ||
    std.mem.Allocator.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L111)

#### `errors.Error.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `errors.Error.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `errors.Error.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `errors.Error.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `errors.Error.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `errors.Error.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `errors.Error.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `errors.Error.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `errors.Error.NonAsciiInHeader`

_Error member._

```zig
error.NonAsciiInHeader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L24)

#### `errors.Error.BadKeywordName`

_Error member._

```zig
error.BadKeywordName
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L25)

#### `errors.Error.BadValueSyntax`

_Error member._

```zig
error.BadValueSyntax
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L26)

#### `errors.Error.UnterminatedString`

_Error member._

```zig
error.UnterminatedString
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L27)

#### `errors.Error.MissingEnd`

_Error member._

```zig
error.MissingEnd
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L28)

#### `errors.Error.BadContinue`

_Error member._

```zig
error.BadContinue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L29)

#### `errors.Error.CardOverflow`

_Error member._

```zig
error.CardOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L30)

#### `errors.Error.StructuralKeyword`

_Error member._

```zig
error.StructuralKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L36)

#### `errors.Error.InvalidHeaderOperation`

_Error member._

```zig
error.InvalidHeaderOperation
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L37)

#### `errors.Error.TransactionConflict`

_Error member._

```zig
error.TransactionConflict
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L38)

#### `errors.Error.BufferTooSmall`

_Error member._

```zig
error.BufferTooSmall
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L39)

#### `errors.Error.WrongValueType`

_Error member._

```zig
error.WrongValueType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L46)

#### `errors.Error.ValueUndefined`

_Error member._

```zig
error.ValueUndefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L47)

#### `errors.Error.KeywordNotFound`

_Error member._

```zig
error.KeywordNotFound
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L48)

#### `errors.Error.MissingRequiredKeyword`

_Error member._

```zig
error.MissingRequiredKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L53)

#### `errors.Error.KeywordOrder`

_Error member._

```zig
error.KeywordOrder
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L54)

#### `errors.Error.BadBitpix`

_Error member._

```zig
error.BadBitpix
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L55)

#### `errors.Error.BadNaxis`

_Error member._

```zig
error.BadNaxis
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L56)

#### `errors.Error.BadDimensions`

_Error member._

```zig
error.BadDimensions
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L57)

#### `errors.Error.WrongHduType`

_Error member._

```zig
error.WrongHduType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L58)

#### `errors.Error.BadExtension`

_Error member._

```zig
error.BadExtension
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L59)

#### `errors.Error.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `errors.Error.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `errors.Error.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `errors.Error.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `errors.Error.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `errors.Error.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `errors.Error.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `errors.Error.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `errors.Error.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `errors.Error.Overflow`

_Error member._

```zig
error.Overflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L77)

#### `errors.Error.PrecisionLoss`

_Error member._

```zig
error.PrecisionLoss
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L78)

#### `errors.Error.NotRepresentable`

_Error member._

```zig
error.NotRepresentable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L79)

#### `errors.Error.NanToInt`

_Error member._

```zig
error.NanToInt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L80)

#### `errors.Error.ChecksumMismatch`

_Error member._

```zig
error.ChecksumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L85)

#### `errors.Error.DatasumMismatch`

_Error member._

```zig
error.DatasumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L86)

#### `errors.Error.UnsupportedCodec`

_Error member._

```zig
error.UnsupportedCodec
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L92)

#### `errors.Error.CorruptTile`

_Error member._

```zig
error.CorruptTile
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L93)

#### `errors.Error.BadTiling`

_Error member._

```zig
error.BadTiling
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L94)

#### `errors.Error.DataConstraintViolated`

_Error member._

```zig
error.DataConstraintViolated
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L95)

#### `errors.Error.BadWcs`

_Error member._

```zig
error.BadWcs
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L100)

#### `errors.Error.UnsupportedProjection`

_Error member._

```zig
error.UnsupportedProjection
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L101)

#### `errors.Error.NonInvertible`

_Error member._

```zig
error.NonInvertible
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L102)

#### `errors.Error.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

#### `errors.Error.OutOfMemory`

_Included through a compiler-reflected composed error set._

```zig
error.OutOfMemory
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L111)

### `errors.cfitsioStatus`

Map a `zigfitsio` error to the nearest CFITSIO numeric status code, for tooling that
must emit compatible codes (FR-ERR-4). This is a pure lookup, not a control-flow
mechanism. Codes follow `fitsio.h`; where no exact CFITSIO equivalent exists the nearest
documented code is used (e.g. `MissingEnd` → 210 `NO_END`).

```zig
pub fn cfitsioStatus(err: Error) c_int
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L119)

## `Error`

The flat union of every error this library can return (FR-ERR-1).

```zig
pub const Error = errors.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L13)

Resolved declaration:

```zig
pub const Error = IoError || HeaderError || HeaderEditError || ValueError || StructError || TableError ||
    ConvError || ChecksumError || CompressError || WcsError || LimitError ||
    std.mem.Allocator.Error
```

### `Error.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

### `Error.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

### `Error.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

### `Error.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

### `Error.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

### `Error.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

### `Error.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

### `Error.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

### `Error.NonAsciiInHeader`

_Error member._

```zig
error.NonAsciiInHeader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L24)

### `Error.BadKeywordName`

_Error member._

```zig
error.BadKeywordName
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L25)

### `Error.BadValueSyntax`

_Error member._

```zig
error.BadValueSyntax
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L26)

### `Error.UnterminatedString`

_Error member._

```zig
error.UnterminatedString
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L27)

### `Error.MissingEnd`

_Error member._

```zig
error.MissingEnd
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L28)

### `Error.BadContinue`

_Error member._

```zig
error.BadContinue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L29)

### `Error.CardOverflow`

_Error member._

```zig
error.CardOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L30)

### `Error.StructuralKeyword`

_Error member._

```zig
error.StructuralKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L36)

### `Error.InvalidHeaderOperation`

_Error member._

```zig
error.InvalidHeaderOperation
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L37)

### `Error.TransactionConflict`

_Error member._

```zig
error.TransactionConflict
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L38)

### `Error.BufferTooSmall`

_Error member._

```zig
error.BufferTooSmall
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L39)

### `Error.WrongValueType`

_Error member._

```zig
error.WrongValueType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L46)

### `Error.ValueUndefined`

_Error member._

```zig
error.ValueUndefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L47)

### `Error.KeywordNotFound`

_Error member._

```zig
error.KeywordNotFound
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L48)

### `Error.MissingRequiredKeyword`

_Error member._

```zig
error.MissingRequiredKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L53)

### `Error.KeywordOrder`

_Error member._

```zig
error.KeywordOrder
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L54)

### `Error.BadBitpix`

_Error member._

```zig
error.BadBitpix
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L55)

### `Error.BadNaxis`

_Error member._

```zig
error.BadNaxis
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L56)

### `Error.BadDimensions`

_Error member._

```zig
error.BadDimensions
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L57)

### `Error.WrongHduType`

_Error member._

```zig
error.WrongHduType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L58)

### `Error.BadExtension`

_Error member._

```zig
error.BadExtension
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L59)

### `Error.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

### `Error.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

### `Error.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

### `Error.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

### `Error.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

### `Error.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

### `Error.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

### `Error.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

### `Error.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

### `Error.Overflow`

_Error member._

```zig
error.Overflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L77)

### `Error.PrecisionLoss`

_Error member._

```zig
error.PrecisionLoss
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L78)

### `Error.NotRepresentable`

_Error member._

```zig
error.NotRepresentable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L79)

### `Error.NanToInt`

_Error member._

```zig
error.NanToInt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L80)

### `Error.ChecksumMismatch`

_Error member._

```zig
error.ChecksumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L85)

### `Error.DatasumMismatch`

_Error member._

```zig
error.DatasumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L86)

### `Error.UnsupportedCodec`

_Error member._

```zig
error.UnsupportedCodec
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L92)

### `Error.CorruptTile`

_Error member._

```zig
error.CorruptTile
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L93)

### `Error.BadTiling`

_Error member._

```zig
error.BadTiling
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L94)

### `Error.DataConstraintViolated`

_Error member._

```zig
error.DataConstraintViolated
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L95)

### `Error.BadWcs`

_Error member._

```zig
error.BadWcs
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L100)

### `Error.UnsupportedProjection`

_Error member._

```zig
error.UnsupportedProjection
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L101)

### `Error.NonInvertible`

_Error member._

```zig
error.NonInvertible
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L102)

### `Error.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `Error.OutOfMemory`

_Included through a compiler-reflected composed error set._

```zig
error.OutOfMemory
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L111)

## `Diagnostics`

Optional non-fatal warning/finding sink threaded through parse and validate (FR-ERR-3).

```zig
pub const Diagnostics = @import("diag.zig").Diagnostics
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L15)

Resolved declaration:

```zig
pub const Diagnostics = struct { ... };
```

### `Diagnostics.last`

_No API documentation comment._

```zig
last: ?Record = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L14)

### `Diagnostics.Record`

One captured failure: the error plus optional location context.

```zig
pub const Record = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L17)

#### `Diagnostics.Record.err`

_No API documentation comment._

```zig
err: Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L18)

#### `Diagnostics.Record.byte_offset`

Byte offset in the stream where the failure occurred.

```zig
byte_offset: ?u64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L20)

#### `Diagnostics.Record.keyword`

The keyword/column name involved (space-padded, ≤ 8 chars).

```zig
keyword: ?[8]u8 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L22)

#### `Diagnostics.Record.hdu_index`

1-based HDU index involved.

```zig
hdu_index: ?u32 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L24)

#### `Diagnostics.Record.detail_buf`

Inline buffer for the offending card text (or other detail).

```zig
detail_buf: [160]u8 = undefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L26)

#### `Diagnostics.Record.detail_len`

_No API documentation comment._

```zig
detail_len: usize = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L27)

#### `Diagnostics.Record.detail`

Borrow the captured detail text.

```zig
pub fn detail(self: *const Record) []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L30)

#### `Diagnostics.Record.init`

Build a record, copying `detail_text` (truncated to the inline capacity).

```zig
pub fn init(err: Error, detail_text: []const u8) Record
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L35)

### `Diagnostics.note`

Record the most-recent failure, overwriting any previous one.

```zig
pub fn note(self: *Diagnostics, rec: Record) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L45)

### `Diagnostics.render`

Render the last record (if any) as a human-readable line.

```zig
pub fn render(self: *const Diagnostics, w: *std.Io.Writer) std.Io.Writer.Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/diag.zig#L50)

## `Limits`

Caller-tunable safety ceilings checked before any allocation or read (NFR-SAFE-1).

```zig
pub const Limits = @import("limits.zig").Limits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L17)

Resolved declaration:

```zig
pub const Limits = struct { ... };
```

### `Limits.max_header_blocks`

Maximum header size in 2880-byte blocks (≈ 460k cards at the default).

```zig
max_header_blocks: u32 = 1 << 14
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/limits.zig#L16)

### `Limits.max_hdu_count`

Maximum number of HDUs scanned in one file.

```zig
max_hdu_count: u32 = 100_000
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/limits.zig#L18)

### `Limits.max_naxis_product`

Maximum pixel count (product of `NAXISn`); guards `NAXISn` overflow.

```zig
max_naxis_product: u64 = 1 << 40
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/limits.zig#L20)

### `Limits.max_heap_bytes`

Maximum `PCOUNT`/heap size in bytes.

```zig
max_heap_bytes: u64 = 1 << 34
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/limits.zig#L22)

### `Limits.max_vla_elems`

Maximum element count of a single VLA descriptor.

```zig
max_vla_elems: u64 = 1 << 30
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/limits.zig#L24)

### `Limits.max_string_value`

Maximum assembled `CONTINUE` string length in bytes.

```zig
max_string_value: u32 = 1 << 20
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/limits.zig#L26)

### `Limits.max_tile_bytes`

Maximum size of a single decompression tile in bytes.

```zig
max_tile_bytes: u64 = 1 << 30
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/limits.zig#L28)

### `Limits.max_open_alloc`

Ceiling on a single allocation request.

```zig
max_open_alloc: u64 = 1 << 32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/limits.zig#L30)

### `Limits.max_matches`

Caller-facing ceiling for a wildcard `Matches` result list; must be ≤ `name.MAX_MATCHES`.
Apply it by building the accumulator with `Matches.withLimit(limits)` for your own
`Header.find` / `columnByName` queries (it clamps to the comptime inline capacity). The
library's internal single-column resolution intentionally uses the full capacity so it can
always detect an ambiguous (≥2-match) name, so this ceiling never narrows that path.

```zig
max_matches: u32 = 4096
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/limits.zig#L36)

## `convert`

Checked numeric crossings between FITS stored and caller types (FR-CONV-1).

```zig
pub const convert = @import("convert.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L19)

### `convert.Mode`

Conversion context. `scalar` is for keyword reads and single cells (precision loss is an
error); `bulk` is for array/column transfers (precision-losing widening is silent).

```zig
pub const Mode = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/convert.zig#L21)

#### `convert.Mode.scalar`

_No API documentation comment._

```zig
scalar
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/convert.zig#L21)

#### `convert.Mode.bulk`

_No API documentation comment._

```zig
bulk
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/convert.zig#L21)

### `convert.cast`

Convert `src` (any runtime int or float) to `Dst` (int or float) under the policy.

```zig
pub fn cast(comptime Dst: type, src: anytype, mode: Mode) ConvError!Dst
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/convert.zig#L24)

## `endian`

Big-endian (FITS on-disk) ↔ native scalar read/write primitives (GC-5).

```zig
pub const endian = @import("endian.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L21)

### `endian.read`

Read a big-endian value of type `T` (int or float) from exactly `@sizeOf(T)` bytes.

```zig
pub inline fn read(comptime T: type, bytes: *const [@sizeOf(T)]u8) T
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/endian.zig#L23)

### `endian.write`

Write `v` of type `T` (int or float) as big-endian into exactly `@sizeOf(T)` bytes.

```zig
pub inline fn write(comptime T: type, v: T, out: *[@sizeOf(T)]u8) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/endian.zig#L29)

### `endian.swapSlice`

Unconditionally byte-swap each element of `items` in place. This is the work
`swapToNative` performs on a little-endian host; exposed directly so the swap logic is
testable on any host (the genuine native big-endian path is covered by the X-CI cell).
Vectorized over the elements' integer representation with a scalar tail; no allocation.

```zig
pub fn swapSlice(comptime T: type, items: []T) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/endian.zig#L39)

### `endian.swapToNative`

Convert a big-endian buffer to native byte order in place (no-op on big-endian hosts or
1-byte elements). Used by bulk image/column paths after a block read (NFR-PERF-2).

```zig
pub fn swapToNative(comptime T: type, items: []T) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/endian.zig#L55)

### `endian.swapToBig`

Convert a native-order buffer to big-endian in place before a bulk write. Identical to
`swapToNative` (byte-swap is its own inverse), named for intent at the call site.

```zig
pub fn swapToBig(comptime T: type, items: []T) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/endian.zig#L62)

## `version`

Library version string (NFR-API-1, FR-UTL-3). Mirrors `build.zig.zon`.

```zig
pub const version = version_mod.version_string
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L25)

Resolved declaration:

```zig
pub const version_string = "0.2.0"
```

## `errorText`

Return a stable, human-readable message for every `Error` value (FR-UTL-3).

```zig
pub const errorText = version_mod.errorText
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L27)

Resolved declaration:

```zig
pub fn errorText(err: errors.Error) []const u8
```

## `cfitsioStatus`

Map an `Error` to the nearest CFITSIO numeric status code (FR-ERR-4).

```zig
pub const cfitsioStatus = errors.cfitsioStatus
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L29)

Resolved declaration:

```zig
pub fn cfitsioStatus(err: Error) c_int
```

## `Device`

The random-access byte-`Device` interface every backend implements (FR-IO-1).

```zig
pub const Device = @import("io/device.zig").Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L33)

Resolved declaration:

```zig
pub const Device = struct { ... };
```

### `Device.ptr`

_No API documentation comment._

```zig
ptr: *anyopaque
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L15)

### `Device.vtable`

_No API documentation comment._

```zig
vtable: *const VTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L16)

### `Device.VTable`

Backend operations used by the type-erased random-access device handle.

```zig
pub const VTable = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L19)

#### `Device.VTable.pread`

Read up to `buf.len` bytes at `offset`; returns the count read (0 ⇒ end).

```zig
pread: *const fn (ctx: *anyopaque, buf: []u8, offset: u64) IoError!usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L21)

#### `Device.VTable.pwrite`

Write up to `buf.len` bytes at `offset`; `null` marks the device read-only.

```zig
pwrite: ?*const fn (ctx: *anyopaque, buf: []const u8, offset: u64) IoError!usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L23)

#### `Device.VTable.getSize`

Current logical size in bytes.

```zig
getSize: *const fn (ctx: *anyopaque) IoError!u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L25)

#### `Device.VTable.setSize`

Grow/truncate to `size`; `null` if the device cannot be resized.

```zig
setSize: ?*const fn (ctx: *anyopaque, size: u64) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L27)

#### `Device.VTable.sync`

Flush any buffered writes to the underlying medium.

```zig
sync: *const fn (ctx: *anyopaque) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L29)

#### `Device.VTable.close`

Release backend resources. Idempotent is not required; call once.

```zig
close: *const fn (ctx: *anyopaque) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L31)

### `Device.pread`

One positioned read; may return a short count.

```zig
pub fn pread(self: Device, buf: []u8, offset: u64) IoError!usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L35)

### `Device.readAll`

Read exactly `buf.len` bytes at `offset`, looping over short reads; a premature end
is `error.EndOfStream`.

```zig
pub fn readAll(self: Device, buf: []u8, offset: u64) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L41)

### `Device.isWritable`

Whether the device accepts writes.

```zig
pub fn isWritable(self: Device) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L51)

### `Device.pwrite`

One positioned write; may return a short count. `error.NotWritable` on a read-only
device.

```zig
pub fn pwrite(self: Device, buf: []const u8, offset: u64) IoError!usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L57)

### `Device.writeAll`

Write exactly `buf.len` bytes at `offset`, looping over short writes.

```zig
pub fn writeAll(self: Device, buf: []const u8, offset: u64) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L63)

### `Device.getSize`

Current logical size in bytes.

```zig
pub fn getSize(self: Device) IoError!u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L74)

### `Device.setSize`

Grow/truncate the device. `error.NotWritable` if unsupported.

```zig
pub fn setSize(self: Device, size: u64) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L79)

### `Device.sync`

Flush buffered writes.

```zig
pub fn sync(self: Device) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L85)

### `Device.close`

Release backend resources.

```zig
pub fn close(self: Device) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/device.zig#L90)

## `MemoryDevice`

In-memory, growable `Device` — the freestanding/WASM backend (FR-IO-2, NFR-PORT-3).

```zig
pub const MemoryDevice = @import("io/memory.zig").MemoryDevice
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L35)

Resolved declaration:

```zig
pub const MemoryDevice = struct { ... };
```

### `MemoryDevice.alloc`

_No API documentation comment._

```zig
alloc: std.mem.Allocator
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/memory.zig#L14)

### `MemoryDevice.buf`

_No API documentation comment._

```zig
buf: std.ArrayList(u8)
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/memory.zig#L15)

### `MemoryDevice.init`

An empty, growable in-memory device.

```zig
pub fn init(allocator: std.mem.Allocator) MemoryDevice
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/memory.zig#L18)

### `MemoryDevice.initBytes`

An in-memory device pre-loaded with a copy of `initial` (e.g. an in-RAM FITS file).

```zig
pub fn initBytes(allocator: std.mem.Allocator, initial: []const u8) std.mem.Allocator.Error!MemoryDevice
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/memory.zig#L23)

### `MemoryDevice.initOwnedBytes`

An in-memory device that takes ownership of an allocator-owned byte slice without copying.
`owned` must have been allocated by `allocator`; the device frees it on `deinit`.

```zig
pub fn initOwnedBytes(allocator: std.mem.Allocator, owned: []u8) MemoryDevice
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/memory.zig#L32)

### `MemoryDevice.deinit`

Free the backing buffer.

```zig
pub fn deinit(self: *MemoryDevice) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/memory.zig#L37)

### `MemoryDevice.bytes`

Borrow the current contents (valid until the next mutating call).

```zig
pub fn bytes(self: *const MemoryDevice) []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/memory.zig#L42)

### `MemoryDevice.device`

A `Device` view of this buffer. The buffer must outlive the `Device` and stay pinned.

```zig
pub fn device(self: *MemoryDevice) Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/memory.zig#L95)

## `FileDevice`

OS file-backed `Device` over `std.fs` (FR-IO-2). Not in the freestanding graph.

```zig
pub const FileDevice = @import("io/file.zig").FileDevice
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L37)

Resolved declaration:

```zig
pub const FileDevice = struct { ... };
```

### `FileDevice.alloc`

_No API documentation comment._

```zig
alloc: std.mem.Allocator
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/file.zig#L31)

### `FileDevice.threaded`

_No API documentation comment._

```zig
threaded: std.Io.Threaded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/file.zig#L32)

### `FileDevice.file`

_No API documentation comment._

```zig
file: std.Io.File
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/file.zig#L33)

### `FileDevice.owns_file`

_No API documentation comment._

```zig
owns_file: bool = true
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/file.zig#L34)

### `FileDevice.open`

Open `path` relative to `dir` with the given access mode.

```zig
pub fn open(allocator: std.mem.Allocator, dir: std.Io.Dir, path: []const u8, access: Access) OpenError!Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/file.zig#L41)

### `FileDevice.openPath`

Open `path` relative to the current working directory.

```zig
pub fn openPath(allocator: std.mem.Allocator, path: []const u8, access: Access) OpenError!Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/file.zig#L54)

### `FileDevice.fromHandle`

Borrow an empty blocking buffered read/write regular file. The caller retains its OS handle
and must keep it open, without concurrent I/O, until this device is closed.

```zig
pub fn fromHandle(allocator: std.mem.Allocator, native_handle: usize) OpenError!Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/file.zig#L60)

## `HttpDevice`

Read-only `Device` over HTTP(S) Range GETs (FR-RMT-3). OS/network leaf; not in the
freestanding graph.

```zig
pub const HttpDevice = @import("io/http.zig").HttpDevice
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L40)

Resolved declaration:

```zig
pub const HttpDevice = struct { ... };
```

### `HttpDevice.alloc`

_No API documentation comment._

```zig
alloc: std.mem.Allocator
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L27)

### `HttpDevice.threaded`

_No API documentation comment._

```zig
threaded: std.Io.Threaded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L28)

### `HttpDevice.client`

_No API documentation comment._

```zig
client: std.http.Client
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L29)

### `HttpDevice.url`

Owned copy of the target URL (re-parsed per request; `std.Uri` borrows this string).

```zig
url: []u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L31)

### `HttpDevice.cache`

Whole-file cache, populated when the server ignores `Range` (200 fallback) or when
the size can only be learned by downloading the body.

```zig
cache: ?MemoryDevice = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L34)

### `HttpDevice.known_size`

Object size learned from a successful HEAD, Content-Range, or whole-body response.
Stable for this device's lifetime; close and reopen to refresh remote metadata.

```zig
known_size: ?u64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L37)

### `HttpDevice.max_cache_bytes`

Upper bound on a whole-body download into `cache`, so a server that ignores `Range` and
streams a huge/endless `200 OK` body cannot grow memory without limit (NFR-SAFE-1).
Defaults to the `Limits.max_open_alloc` default (4 GiB); tune on the struct if needed.

```zig
max_cache_bytes: u64 = 1 << 32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L41)

### `HttpDevice.redirect_buf`

Scratch for `receiveHead` redirect following.

```zig
redirect_buf: [16 * 1024]u8 = undefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L43)

### `HttpDevice.transfer_buf`

Scratch for the body reader.

```zig
transfer_buf: [64 * 1024]u8 = undefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L45)

### `HttpDevice.open`

Open `url` (http or https) as a read-only device. No request is issued here; the first
connection is made lazily on the first `pread`/`getSize`. A malformed URL is
`error.ReadFailed`.

```zig
pub fn open(allocator: std.mem.Allocator, url: []const u8) OpenError!Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/http.zig#L50)

## `block`

2880-byte FITS block sizing/padding helpers (§3.1).

```zig
pub const block = @import("io/block.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L42)

### `block.BLOCK`

A FITS logical block.

```zig
pub const BLOCK: usize = 2880
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L13)

### `block.CARD`

A header card.

```zig
pub const CARD: usize = 80
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L15)

### `block.CARDS_PER_BLOCK`

Cards per block (2880 / 80).

```zig
pub const CARDS_PER_BLOCK: usize = BLOCK / CARD
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L17)

### `block.DEFAULT_WINDOW_BLOCKS`

Default read/write window in blocks (~64 KiB rounded to a block multiple).

```zig
pub const DEFAULT_WINDOW_BLOCKS: usize = 23
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L19)

### `block.Fill`

Padding fill kind (FR-IO-2): header units and ASCII-table data pad with space; all other
data units pad with zero.

```zig
pub const Fill = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L23)

#### `block.Fill.space`

_No API documentation comment._

```zig
space
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L23)

#### `block.Fill.zero`

_No API documentation comment._

```zig
zero
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L23)

### `block.roundUpBlocks`

Round `n` up to the next multiple of `BLOCK`, saturating at the largest block multiple
that fits `u64` instead of overflowing. A data unit declared within `BLOCK-1` of the
`u64` ceiling is only reachable from a malformed `GCOUNT`/`PCOUNT`/`NAXISn` (`dataByteCount`),
so it yields a huge-but-finite offset that a later read rejects cleanly (EndOfStream /
"data extends past EOF") rather than panicking during the eager HDU scan (NFR-SAFE-1/2).

```zig
pub fn roundUpBlocks(n: u64) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L37)

### `block.BlockReader`

A block-aligned read cache over a `Device`.

```zig
pub const BlockReader = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L46)

#### `block.BlockReader.dev`

_No API documentation comment._

```zig
dev: Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L47)

#### `block.BlockReader.alloc`

_No API documentation comment._

```zig
alloc: std.mem.Allocator
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L48)

#### `block.BlockReader.window`

_No API documentation comment._

```zig
window: []u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L49)

#### `block.BlockReader.window_off`

_No API documentation comment._

```zig
window_off: u64 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L50)

#### `block.BlockReader.valid`

_No API documentation comment._

```zig
valid: usize = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L51)

#### `block.BlockReader.loaded`

_No API documentation comment._

```zig
loaded: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L52)

#### `block.BlockReader.init`

Create a reader with a window of `window_blocks` blocks (0 ⇒ default).

```zig
pub fn init(allocator: std.mem.Allocator, dev: Device, window_blocks: usize) std.mem.Allocator.Error!BlockReader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L55)

#### `block.BlockReader.deinit`

Release the block-aligned read window allocated by `init`.

```zig
pub fn deinit(self: *BlockReader) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L62)

#### `block.BlockReader.cardAt`

Borrow the 80-byte card at 0-based card index `idx`. Cards never straddle a block (36
per block), so a block-aligned window always contains the whole card.

```zig
pub fn cardAt(self: *BlockReader, idx: u64) IoError!*const [CARD]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L87)

#### `block.BlockReader.bytes`

Copy `into.len` bytes starting at device offset `off`. Small ranges use the window;
large bulk ranges read directly from the device to avoid polluting the cache.

```zig
pub fn bytes(self: *BlockReader, off: u64, into: []u8) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L96)

### `block.BlockWriter`

A block-aligned write accumulator over a `Device`.

```zig
pub const BlockWriter = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L108)

#### `block.BlockWriter.dev`

_No API documentation comment._

```zig
dev: Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L109)

#### `block.BlockWriter.alloc`

_No API documentation comment._

```zig
alloc: std.mem.Allocator
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L110)

#### `block.BlockWriter.buf`

_No API documentation comment._

```zig
buf: []u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L111)

#### `block.BlockWriter.len`

_No API documentation comment._

```zig
len: usize = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L112)

#### `block.BlockWriter.base`

_No API documentation comment._

```zig
base: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L113)

#### `block.BlockWriter.init`

Create a writer staging into `window_blocks` blocks (0 ⇒ default), starting at
device offset `start_off`.

```zig
pub fn init(allocator: std.mem.Allocator, dev: Device, start_off: u64, window_blocks: usize) std.mem.Allocator.Error!BlockWriter
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L117)

#### `block.BlockWriter.deinit`

Release the staging buffer allocated by `init`.

```zig
pub fn deinit(self: *BlockWriter) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L124)

#### `block.BlockWriter.write`

Append `data`, flushing complete blocks as the staging buffer fills.

```zig
pub fn write(self: *BlockWriter, data: []const u8) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L129)

#### `block.BlockWriter.pad`

Pad the current unit to a block boundary with `fill` and flush everything staged.
After this the writer is block-aligned for the next unit.

```zig
pub fn pad(self: *BlockWriter, fill: Fill) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L154)

#### `block.BlockWriter.tell`

Device offset where the next written byte will land.

```zig
pub fn tell(self: *const BlockWriter) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/block.zig#L169)

## `stream`

Sequential-stream + whole-file gzip backend helpers (FR-IO-3, FR-RMT-1).

```zig
pub const stream = @import("io/stream.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L44)

### `stream.materialize`

Read every remaining byte of a sequential `reader` into a fresh in-memory `Device`,
bounded by `max_bytes` (NFR-SAFE-1). The returned `MemoryDevice` owns its buffer; call
`deinit` on it. This is how stdin and gzip streams gain seekable random access.

```zig
pub fn materialize(
    allocator: std.mem.Allocator,
    reader: *std.Io.Reader,
    max_bytes: u64,
) (LimitError || std.mem.Allocator.Error)!MemoryDevice
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/stream.zig#L20)

### `stream.drainAll`

Write all of `bytes` to a sequential `writer` (e.g. stdout or a gzip sink), flushing.

```zig
pub fn drainAll(writer: *std.Io.Writer, bytes: []const u8) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/stream.zig#L35)

### `stream.GzipError`

Local error for the gzip decode path: a malformed/truncated container or a deflate stream
that fails to inflate. The shared gzip decoder checks every member's CRC32 and ISIZE
after the stdlib consumes its footer. Container and deflate faults collapse into one
typed value so callers fail-fast (FR-ERR-1/2) instead of
panicking on garbage input (NFR-INTEROP-1). Defined locally because `errors.zig`'s
`CompressError` is the *tiled*-image codec set, not the whole-file gzip container.

```zig
pub const GzipError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/stream.zig#L46)

#### `stream.GzipError.Corrupt`

_Error member._

```zig
error.Corrupt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/stream.zig#L46)

### `stream.materializeGzip`

Transparently decompress a whole-file gzip stream (`*.fits.gz`, FR-RMT-2) into a fresh
in-memory `Device` so the higher layers get the random access they assume (§8.1). The
RFC-1952 container (10-byte header, CRC32 + ISIZE footer) is parsed by
`std.compress.flate.Decompress` with `Container.gzip` — never hand-rolled.

The *decompressed* size is bounded by `max_bytes` (NFR-SAFE-1): a payload that inflates to
more than `max_bytes` is rejected with `error.LimitExceeded` rather than exhausting memory on
a zip-bomb. The returned `MemoryDevice` owns its buffer; call `deinit` on it.

Errors: `LimitExceeded` (inflated size exceeds the ceiling), `OutOfMemory`, or `Corrupt`
(bad/garbage/truncated gzip — surfaced as a typed error, never a panic).

```zig
pub fn materializeGzip(
    allocator: std.mem.Allocator,
    reader: *std.Io.Reader,
    max_bytes: u64,
) (LimitError || std.mem.Allocator.Error || GzipError)!MemoryDevice
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/stream.zig#L64)

### `stream.compressToGzip`

gzip-compress `bytes` into `writer` (the output side of whole-file gzip, FR-RMT-2) and
flush. The RFC-1952 container is produced by `std.compress.flate.Compress` with
`Container.gzip` (header at init, CRC32 + ISIZE footer at `finish`) — never hand-rolled.

`writer` must be a buffered sink (its buffer must exceed 8 bytes, per `Compress.init`).
The 64 KiB deflate window is taken from `allocator`; if that scratch cannot be obtained the
compression cannot proceed and is surfaced as `error.WriteFailed` (the only `IoError`-shaped
outcome — this function never returns `Allocator.Error`).

```zig
pub fn compressToGzip(
    allocator: std.mem.Allocator,
    writer: *std.Io.Writer,
    bytes: []const u8,
) IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/stream.zig#L84)

### `stream.inflateGzipToDevice`

Inflate in-memory whole-file gzip bytes (`compressed`) into a fresh seekable `MemoryDevice` —
the random-access form the upper FITS layers require (§8.1, FR-RMT-2). This is the wiring used
by `Fits.openGzip`: a corrupt or truncated container is mapped to `error.ReadFailed` so callers
receive a typed `IoError` instead of the codec-local `GzipError`. The *decompressed* size is
bounded by `max_bytes` (NFR-SAFE-1). The returned device owns its buffer; call `deinit`.

```zig
pub fn inflateGzipToDevice(
    allocator: std.mem.Allocator,
    compressed: []const u8,
    max_bytes: u64,
) (IoError || LimitError || std.mem.Allocator.Error)!MemoryDevice
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/stream.zig#L112)

### `stream.compressDeviceToGzip`

Gzip-compress every byte of `src` (a random-access `Device`) into `writer`, producing a
whole-file gzip container (the export side of FR-RMT-2, used by `Fits.saveGzipFile`). The whole
device is read into a bounded scratch buffer (`max_bytes`, NFR-SAFE-1) and handed to
`compressToGzip`. `writer` must be a buffered sink (see `compressToGzip`).

```zig
pub fn compressDeviceToGzip(
    allocator: std.mem.Allocator,
    src: Device,
    writer: *std.Io.Writer,
    max_bytes: u64,
) (IoError || LimitError || std.mem.Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/io/stream.zig#L128)

## `Matches`

Wildcard match accumulator with the explicit multi-match contract (FR-UTL-4).

```zig
pub const Matches = @import("header/name.zig").Matches
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L48)

Resolved declaration:

```zig
pub const Matches = struct { ... };
```

### `Matches.buf`

Backing store of 0-based indices (e.g. column or card positions). Only `buf[0..len]`
is meaningful; the tail is `undefined`.

```zig
buf: [MAX_MATCHES]u32 = undefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/name.zig#L40)

### `Matches.len`

Number of valid entries in `buf`.

```zig
len: usize = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/name.zig#L42)

### `Matches.overflow`

Set `true` when more matches existed than fit (the list was truncated at `cap`).

```zig
overflow: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/name.zig#L44)

### `Matches.cap`

Effective ceiling on the accumulated count (≤ `MAX_MATCHES`). Defaults to the full inline
capacity; set from a handle's `Limits.max_matches` via `withLimit` to enforce a lower
runtime ceiling (FR-UTL-4 / NFR-SAFE-1).

```zig
cap: u32 = MAX_MATCHES
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/name.zig#L48)

### `Matches.withLimit`

A `Matches` whose effective ceiling is the handle's `Limits.max_matches` (clamped to the
comptime inline capacity, so it is always safe to index `buf`).

```zig
pub fn withLimit(lim: limits.Limits) Matches
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/name.zig#L52)

### `Matches.slice`

The ordered list of matched indices accumulated so far.

```zig
pub fn slice(self: *const Matches) []const u32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/name.zig#L57)

### `Matches.at`

The `i`-th matched index. Caller must ensure `i < len`.

```zig
pub fn at(self: *const Matches, i: usize) u32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/name.zig#L62)

### `Matches.add`

Append `idx` to the list, preserving insertion order. If the buffer is full the index
is dropped and `overflow` is set `true`; existing entries are never disturbed.

```zig
pub fn add(self: *Matches, idx: u32) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/name.zig#L68)

### `Matches.reset`

Clear the list for reuse: `len` and `overflow` return to zero/false. `buf` is left
as-is (its stale tail is unreachable through `slice`/`at`).

```zig
pub fn reset(self: *Matches) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/name.zig#L81)

## `KeywordValue`

A parsed FITS keyword value (FR-HDR-3).

```zig
pub const KeywordValue = @import("header/value.zig").KeywordValue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L50)

Resolved declaration:

```zig
pub const KeywordValue = union { ... };
```

### `KeywordValue.int`

Signed integer value (FITS 4.0 §4.2.3).

```zig
int: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/value.zig#L33)

### `KeywordValue.float`

Real floating value (FITS 4.0 §4.2.4); FORTRAN `D` exponents are mapped to `E` on read.

```zig
float: f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/value.zig#L35)

### `KeywordValue.complex_int`

Complex integer pair `[real, imaginary]` (FITS 4.0 §4.2.5).

```zig
complex_int: [2]i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/value.zig#L37)

### `KeywordValue.complex_float`

Complex floating pair `[real, imaginary]` (FITS 4.0 §4.2.6).

```zig
complex_float: [2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/value.zig#L39)

### `KeywordValue.logical`

Logical value: `T` (true) or `F` (false) (FITS 4.0 §4.2.2).

```zig
logical: bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/value.zig#L41)

### `KeywordValue.string`

Character string (FITS 4.0 §4.2.1). Allocator-owned; `''` un-escaped to `'`; trailing
blanks trimmed. `''` ⇒ length 0; all-blank ⇒ a single space.

```zig
string: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/value.zig#L44)

### `KeywordValue.undefined`

Value indicator present but the value field is blank (the *undefined* value).

```zig
undefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/value.zig#L46)

### `KeywordValue.deinit`

Release any owned memory. Frees the `.string` payload; a no-op for every other variant.

```zig
pub fn deinit(self: KeywordValue, alloc: std.mem.Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/value.zig#L49)

## `Card`

An 80-byte header card with byte-exact round-trip (FR-HDR-1).

```zig
pub const Card = @import("header/card.zig").Card
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L52)

Resolved declaration:

```zig
pub const Card = struct { ... };
```

### `Card.raw`

The verbatim 80 on-disk bytes (printable ASCII). Unmodified cards round-trip exactly.

```zig
raw: [80]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L24)

### `Card.name`

The normalized 8-byte keyword name (upper-cased, space-padded) from bytes 1–8.

```zig
name: Name
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L26)

### `Card.kind`

The classification of this card (see `classify`).

```zig
kind: Kind
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L28)

### `Card.Kind`

What a card *is*, per the `FR-HDR-6` classification rule.

```zig
pub const Kind = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L31)

#### `Card.Kind.value`

A keyword with a value: `= ` indicator in bytes 9–10 and a non-commentary name.

```zig
value
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L33)

#### `Card.Kind.commentary`

`COMMENT`/`HISTORY`, or a blank keyword with free text — free text in bytes 9–80.

```zig
commentary
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L35)

#### `Card.Kind.blank`

An entirely blank card (all 80 bytes are spaces).

```zig
blank
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L37)

#### `Card.Kind.end`

The `END` card that terminates the header.

```zig
end
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L39)

#### `Card.Kind.continuation`

A `CONTINUE` long-string continuation card (commentary-like; classified by name).

```zig
continuation
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L41)

### `Card.parse`

Parse exactly 80 bytes into a `Card`, validating and classifying without allocating.

Every byte must be printable ASCII (`0x20`–`0x7E`); any control or high byte yields
`error.NonAsciiInHeader`. The keyword field (bytes 1–8) is normalized via `Name.parse`,
which rejects an illegal name alphabet with `error.BadKeywordName`. The `raw` bytes are
copied verbatim, so `bytes()` reproduces the input exactly.

```zig
pub fn parse(raw: *const [80]u8) HeaderError!Card
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L50)

### `Card.buildValue`

Build a value card `NAME    = <value> / comment` into 80 space-padded bytes.

The name is normalized (`Name.parseStrict` errors on a bad alphabet or on blanks
that are not trailing padding); the value indicator `= ` is placed in bytes 9–10;
`v` is rendered into the value field by `value.zig` (fixed-format for numbers and
logicals), followed by `/ comment` when `comment` is non-null. When it fits, a short
free-format value is padded through column 30 so the comment slash occupies canonical
column 32, matching standard FITS writers. A non-finite real
(NaN/Inf) yields `error.BadValueSyntax` — the FITS real grammar cannot express it
(`value.requireFinite`). A value or comment
too long for the 70-byte field yields `error.CardOverflow`; the result is re-parsed
so its `kind` reflects the `FR-HDR-6` rule (e.g. a commentary name stays commentary
even with the indicator present).

```zig
pub fn buildValue(name_field: []const u8, v: value.KeywordValue, comment: ?[]const u8) HeaderError!Card
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L71)

### `Card.bytes`

The canonical 80 on-disk bytes — the round-trip source of truth (`FR-HDR-5`).

```zig
pub fn bytes(self: *const Card) *const [80]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L93)

### `Card.valueField`

The value field: card bytes 11–80 (0-based indices 10–80). Meaningful for `.value`
cards; pass to `value.parseValue`/`value.parseComment`. Returned untrimmed.

```zig
pub fn valueField(self: *const Card) []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L99)

### `Card.commentaryText`

The commentary free text: card bytes 9–80 (0-based indices 8–80). Meaningful for
`.commentary`/`.continuation` cards. Returned untrimmed.

```zig
pub fn commentaryText(self: *const Card) []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/card.zig#L105)

## `hierarch`

HIERARCH long-keyword convention helpers (FR-HDR-9).

```zig
pub const hierarch = @import("header/hierarch.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L54)

### `hierarch.isHierarch`

Whether `card` uses the HIERARCH convention. A fixed-format value card whose literal keyword
is `HIERARCH` is not a convention card.

```zig
pub fn isHierarch(card: *const Card) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/hierarch.zig#L22)

### `hierarch.requiresConvention`

Whether a public keyword spelling requires the HIERARCH convention rather than the fixed
eight-byte keyword field.

```zig
pub fn requiresConvention(name: []const u8) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/hierarch.zig#L28)

### `hierarch.keyword`

The hierarchical keyword name of a `HIERARCH` card — the text between `HIERARCH` and the
first `=`, with runs of spaces collapsed to single spaces, written into `out`. Returns the
slice of `out` used, or `null` if `card` is not a well-formed `HIERARCH` card. `out` should
be at least 70 bytes.

```zig
pub fn keyword(card: *const Card, out: []u8) ?[]const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/hierarch.zig#L38)

### `hierarch.valueField`

The raw value field of a `HIERARCH` card — everything after the first `=` (the value plus any
`/ comment`), analogous to `Card.valueField()` for a fixed-format card. `null` if `card` is not
a well-formed `HIERARCH` card (no `=`). `value.parseValue`/`value.parseComment` accept the slice
unchanged, so header getters can route HIERARCH cards through it instead of the fixed columns
11–80 (which for a HIERARCH card fall inside the keyword, not the value).

```zig
pub fn valueField(card: *const Card) ?[]const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/hierarch.zig#L65)

### `hierarch.parseValue`

Parse the value of a `HIERARCH` card (everything after the first `=`). Allocates a string
payload via `alloc`. `null` if `card` is not a well-formed `HIERARCH` card.

```zig
pub fn parseValue(alloc: Allocator, card: *const Card) (HeaderError || errors.ValueError || Allocator.Error)!?value.KeywordValue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/hierarch.zig#L74)

### `hierarch.build`

Build one `HIERARCH` card for hierarchical name `name` (spaced tokens) with value `v` and an
optional comment. A leading `HIERARCH ` spelling is accepted and stripped, so it is never
doubled on output. `error.CardOverflow` if the complete card does not fit in 80 bytes;
`error.BadValueSyntax` for a non-finite real (`value.requireFinite`). For a string/comment that
needs the long-string convention, use `split`.

```zig
pub fn build(name: []const u8, v: value.KeywordValue, comment: ?[]const u8) HeaderError!Card
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/hierarch.zig#L86)

### `hierarch.split`

Build the complete physical-card run for a `HIERARCH` value.

A value that fits is returned as one ordinary `HIERARCH` card. Long strings use the registered
`CONTINUE` convention: the base card has the variable capacity left by the hierarchical name,
later fragments use the standard `CONTINUE  ` prefix, and a comment is placed on the final data
fragment when it fits or on a dedicated `CONTINUE  '' / comment` card otherwise. String quotes
are escaped before chunking and a cut never splits a `''` pair. Non-string values never
continue: the value must fit in full, while an overflowing comment is truncated at column 80,
matching the binding behavior.

`name` may be either `ESO DET CHIP` or `HIERARCH ESO DET CHIP` (case-insensitive prefix). The
returned card slice is allocator-owned; free the slice, not individual cards.

```zig
pub fn split(alloc: Allocator, name: []const u8, v: value.KeywordValue, comment: ?[]const u8) (HeaderError || Allocator.Error)![]Card
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/hierarch.zig#L116)

### `hierarch.matchName`

Case-insensitive comparison of a `HIERARCH` card's name to `query`. `query` may be the
spaced token form (`ESO DET CHIP1 NAME`) or the full form (`HIERARCH ESO DET CHIP1 NAME`).

```zig
pub fn matchName(card: *const Card, query: []const u8) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/hierarch.zig#L345)

## `continuation`

`CONTINUE` long-string convention helpers — assemble/split (FR-HDR-8). (`continue` is a Zig
keyword, so the module is exported as `continuation`.)

```zig
pub const continuation = @import("header/continue.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L57)

### `continuation.CHUNK`

Max string columns that fit in one card's value field alongside the continuation `&`:
the 70-column value field holds `'` + 67 columns + `&` + `'`. Counts *escaped* text — a
`''` pair occupies two columns.

```zig
pub const CHUNK: usize = 67
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/continue.zig#L22)

### `continuation.LAST_CHUNK`

Max string columns in a final (non-continued) card: `'` + 68 columns + `'`.

```zig
pub const LAST_CHUNK: usize = 68
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/continue.zig#L24)

### `continuation.Assembled`

The result of `assemble`: the owned reassembled string and the number of cards it spanned
(the primary plus its `CONTINUE` cards).

```zig
pub const Assembled = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/continue.zig#L28)

#### `continuation.Assembled.value`

_No API documentation comment._

```zig
value: []u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/continue.zig#L29)

#### `continuation.Assembled.consumed`

_No API documentation comment._

```zig
consumed: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/continue.zig#L30)

### `continuation.assemble`

Reassemble the long string value beginning at card `i`. Returns `null` when card `i` is
not a string value that actually continues (so the caller uses the single-card value as-is,
keeping any literal trailing `&`). The returned `value` is allocator-owned.

```zig
pub fn assemble(alloc: Allocator, cards: []const Card, i: usize, max_len: usize) (HeaderError || errors.LimitError || Allocator.Error)!?Assembled
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/continue.zig#L36)

### `continuation.split`

Split a string value into a primary card plus `CONTINUE` cards (FR-HDR-8). Short strings
that fit in one card produce a single card. The returned slice is allocator-owned (free it
and not the individual cards). `name` is the keyword; `comment` is attached to the last card.

```zig
pub fn split(alloc: Allocator, name: []const u8, str: []const u8, comment: ?[]const u8) (HeaderError || Allocator.Error)![]Card
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/continue.zig#L52)

### `continuation.endsWithSentinel`

Whether a raw value field holds a *string* whose content ends with the `&` continuation
sentinel (trailing blanks inside the quotes are not significant, FITS 4.0 §4.2.1).
Allocation-free; mirrors `value.parseString`'s `''`-escape and lone-quote-closes rules so it
always agrees with `assemble` about which cards continue. Used by `Header.delete` to remove
a long string's CONTINUE run together with its base card.

```zig
pub fn endsWithSentinel(field: []const u8) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/continue.zig#L131)

## `logical_header`

Binding-facing, lossless logical projection of physical header cards.

```zig
pub const logical_header = @import("header/logical.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L59)

### `logical_header.EntryKind`

Classification of one logical header entry after any CONTINUE run has been folded.

```zig
pub const EntryKind = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L17)

#### `logical_header.EntryKind.value`

_No API documentation comment._

```zig
value
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L17)

#### `logical_header.EntryKind.commentary`

_No API documentation comment._

```zig
commentary
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L17)

#### `logical_header.EntryKind.blank`

_No API documentation comment._

```zig
blank
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L17)

#### `logical_header.EntryKind.other`

_No API documentation comment._

```zig
other
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L17)

### `logical_header.Value`

Decoded value representation used by the logical header projection.

`none` belongs to non-valued entries, while `integer_text` and `raw_token` preserve valid FITS
content that cannot be represented by the narrower typed variants without losing information.

```zig
pub const Value = union { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L23)

#### `logical_header.Value.none`

_No API documentation comment._

```zig
none
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L24)

#### `logical_header.Value.undefined`

_No API documentation comment._

```zig
undefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L25)

#### `logical_header.Value.logical`

_No API documentation comment._

```zig
logical: bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L26)

#### `logical_header.Value.int64`

_No API documentation comment._

```zig
int64: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L27)

#### `logical_header.Value.integer_text`

_No API documentation comment._

```zig
integer_text: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L28)

#### `logical_header.Value.float64`

_No API documentation comment._

```zig
float64: f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L29)

#### `logical_header.Value.string`

_No API documentation comment._

```zig
string: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L30)

#### `logical_header.Value.raw_token`

_No API documentation comment._

```zig
raw_token: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L31)

### `logical_header.Entry`

One logical header entry and the physical-card span from which it was decoded.

Every text slice borrows storage from the owning `Snapshot.arena` or `ParsedAt.arena`.

```zig
pub const Entry = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L37)

#### `logical_header.Entry.kind`

_No API documentation comment._

```zig
kind: EntryKind
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L38)

#### `logical_header.Entry.value`

_No API documentation comment._

```zig
value: Value = .none
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L39)

#### `logical_header.Entry.keyword`

_No API documentation comment._

```zig
keyword: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L40)

#### `logical_header.Entry.commentary_text`

_No API documentation comment._

```zig
commentary_text: []const u8 = ""
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L41)

#### `logical_header.Entry.comment`

_No API documentation comment._

```zig
comment: ?[]const u8 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L42)

#### `logical_header.Entry.physical_first`

_No API documentation comment._

```zig
physical_first: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L43)

#### `logical_header.Entry.physical_count`

_No API documentation comment._

```zig
physical_count: usize = 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L44)

#### `logical_header.Entry.hierarch`

_No API documentation comment._

```zig
hierarch: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L45)

#### `logical_header.Entry.continued`

_No API documentation comment._

```zig
continued: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L46)

#### `logical_header.Entry.malformed`

_No API documentation comment._

```zig
malformed: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L47)

### `logical_header.Snapshot`

Allocator-owned logical projection of a complete physical FITS header.

Entry text slices point into `arena`; release both arrays together with `deinit`.

```zig
pub const Snapshot = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L83)

#### `logical_header.Snapshot.entries`

_No API documentation comment._

```zig
entries: []Entry
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L84)

#### `logical_header.Snapshot.arena`

_No API documentation comment._

```zig
arena: []u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L85)

#### `logical_header.Snapshot.physical_count`

_No API documentation comment._

```zig
physical_count: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L86)

#### `logical_header.Snapshot.deinit`

Release the entry array and shared text arena, leaving an empty snapshot.

```zig
pub fn deinit(self: *Snapshot, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L89)

#### `logical_header.Snapshot.build`

Decode physical cards through END into an owned logical snapshot under `limits`.

```zig
pub fn build(alloc: Allocator, cards: []const Card, limits: Limits) (errors.HeaderError || errors.LimitError || Allocator.Error)!Snapshot
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L96)

### `logical_header.ParsedAt`

One valued logical record parsed at a physical-card index. Unlike `Snapshot.build`, this owns
only the arena for the requested record and visits only that card plus its CONTINUE run. All
slices in `entry` point into `arena` and remain valid until `deinit`.

```zig
pub const ParsedAt = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L157)

#### `logical_header.ParsedAt.entry`

_No API documentation comment._

```zig
entry: Entry
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L158)

#### `logical_header.ParsedAt.arena`

_No API documentation comment._

```zig
arena: []u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L159)

#### `logical_header.ParsedAt.deinit`

Release the text arena owned by this run-local parse.

```zig
pub fn deinit(self: *ParsedAt, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L162)

### `logical_header.parseAt`

Parse the valued record beginning at `first`. Returns `null` for END, commentary, blank, and
orphaned CONTINUE cards. This is the run-local counterpart to `Snapshot.build`: it deliberately
does not inspect unrelated cards before or after the requested logical record.

```zig
pub fn parseAt(alloc: Allocator, cards: []const Card, first: usize, limits: Limits) (errors.HeaderError || errors.LimitError || Allocator.Error)!?ParsedAt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/logical.zig#L171)

## `Header`

The ordered cards of one HDU header (FR-HDR-5/7/11).

```zig
pub const Header = @import("header/header.zig").Header
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L61)

Resolved declaration:

```zig
pub const Header = struct { ... };
```

### `Header.cards`

_No API documentation comment._

```zig
cards: std.ArrayList(Card) = .empty
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L30)

### `Header.inherit`

Opt-in `INHERIT` fall-through to the primary header (FR-HDR-14); `null` disables it.
Set via `setInherit`. Never changes the bytes written — it only affects lookups.

```zig
inherit: ?*const Header = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L33)

### `Header.initEmpty`

An empty header (no cards). Add cards with `append`/`appendValue` or fill via `parse`.

```zig
pub fn initEmpty() Header
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L36)

### `Header.deinit`

Free the card list. Cards own no heap (just their 80 raw bytes), so this is all that is
needed.

```zig
pub fn deinit(self: *Header, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L42)

### `Header.parse`

Parse a header from `reader`, starting at absolute card index `first_card`, scanning up
to `max_cards` cards for the terminating `END`. The `END` card is included in the stored
list. Returns the number of cards consumed (including `END`); the header occupies
`ceil(consumed / 36)` blocks. `error.MissingEnd` if `END` is not found within the budget.

```zig
pub fn parse(alloc: Allocator, reader: *block.BlockReader, first_card: u64, max_cards: usize) (HeaderError || errors.IoError || Allocator.Error)!struct { header: Header, cards_consumed: u64 }
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L50)

### `Header.count`

Number of cards (including `END`).

```zig
pub fn count(self: *const Header) usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L67)

### `Header.at`

The `n`-th card (0-based). Caller ensures `n < count()`.

```zig
pub fn at(self: *const Header, n: usize) *const Card
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L72)

### `Header.setInherit`

Enable `INHERIT` fall-through to `parent` (the primary header), or pass `null` to
disable. Opt-in and read-only in effect (FR-HDR-14); serialization is unaffected.

```zig
pub fn setInherit(self: *Header, parent: ?*const Header) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L78)

### `Header.get`

Borrow the first card whose keyword name matches `name` (case-insensitive). Returns
`error.KeywordNotFound` when there is none. `END` is not matchable by name here. When
`INHERIT` is enabled and `name` is inheritable, a local miss falls through to the parent.

```zig
pub fn get(self: *const Header, name: []const u8) ValueError!*const Card
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L85)

### `Header.has`

Whether a keyword named `name` exists (case-insensitive), honoring `INHERIT`.

```zig
pub fn has(self: *const Header, name: []const u8) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L94)

### `Header.getValue`

Read a numeric or logical keyword as `T`, applying checked FITS-to-host conversion.
String and aggregate values are available through `getString` and `getValueUnion`.

```zig
pub fn getValue(self: *const Header, comptime T: type, name: []const u8) (ValueError || ConvError || HeaderError)!T
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L153)

### `Header.getString`

Read a string-valued keyword as an owned, allocator-backed slice (caller frees). The
`''` escape and trailing-blank rules are applied (FR-HDR-3). `error.WrongValueType` if
the value is not a string.

```zig
pub fn getString(self: *const Header, alloc: Allocator, name: []const u8) (ValueError || HeaderError || Allocator.Error)![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L187)

### `Header.getLongString`

Read a (possibly `CONTINUE`-continued) long string value as one owned slice (caller
frees). Walks the base card plus any following `CONTINUE` cards via the long-string
convention (FR-HDR-8, §4.2.1.2); a value that does not actually continue (including any
literal trailing `&`) is returned as its single-card string. `error.KeywordNotFound` if
absent, `error.WrongValueType` if not a string, `error.ValueUndefined` for a blank field.
Honors `INHERIT` like `get`/`getString`.

```zig
pub fn getLongString(self: *const Header, alloc: Allocator, name: []const u8) (ValueError || HeaderError || errors.LimitError || Allocator.Error)![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L206)

### `Header.getHierarch`

Read the value of a `HIERARCH` long-keyword card by its hierarchical name — either the
spaced-token form (`ESO DET CHIP1 NAME`) or the full `HIERARCH …` spelling — as a parsed
`KeywordValue` (FR-HDR-9). A `.string` payload is allocator-owned (caller `deinit`s it);
other variants own nothing. `error.KeywordNotFound` if no `HIERARCH` card matches.

```zig
pub fn getHierarch(self: *const Header, alloc: Allocator, name: []const u8) (ValueError || HeaderError || Allocator.Error)!value.KeywordValue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L225)

### `Header.getValueUnion`

Read keyword `name` as the full parsed `KeywordValue` union, exposing every value type —
including the `complex_int`/`complex_float`/`undefined` variants that the scalar
`getValue` cannot return (FR-HDR-3). A `.string` payload is allocator-owned (caller
`deinit`s it); other variants own nothing. `error.KeywordNotFound` if absent.

```zig
pub fn getValueUnion(self: *const Header, alloc: Allocator, name: []const u8) (ValueError || HeaderError || Allocator.Error)!value.KeywordValue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L239)

### `Header.getComplex`

Read a complex-valued keyword (FITS 4.0 §4.2.5/§4.2.6) as `[2]f64` `{real, imaginary}`.
A `complex_int` is widened to floats and a real/integer scalar is taken as `{value, 0}`
(FR-HDR-3, FR-CONV-1). `error.WrongValueType` for a string/logical value,
`error.ValueUndefined` for a blank field, `error.KeywordNotFound` if absent. No allocation.

```zig
pub fn getComplex(self: *const Header, name: []const u8) (ValueError || HeaderError)![2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L248)

### `Header.comment`

The parsed `/ comment` of keyword `name`, borrowed from the card's bytes, or `null` if
the keyword is absent or has no comment (FR-HDR-5).

```zig
pub fn comment(self: *const Header, name: []const u8) ?[]const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L267)

### `Header.find`

Fill `out` with the indices of all cards whose names match the wildcard `pattern`
(`*`/`?`/`#`, case-insensitive). Sets `out.overflow` if there were more than fit
(FR-UTL-4). `out` is reset first.

```zig
pub fn find(self: *const Header, pattern: []const u8, out: *Matches) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L290)

### `Header.append`

Append a pre-built card.

```zig
pub fn append(self: *Header, alloc: Allocator, card: Card) Allocator.Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L308)

### `Header.appendValue`

Build and append a value card `NAME = value / comment` (FR-HDR-11 partial; full edits
in HDR-3b).

```zig
pub fn appendValue(self: *Header, alloc: Allocator, name: []const u8, v: value.KeywordValue, comment_text: ?[]const u8) (HeaderError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L314)

### `Header.appendLongString`

Append a string value of any length using the `CONTINUE` long-string convention
(FR-HDR-8, §4.2.1.2): a base value card whose value ends with the `&` continuation marker
plus one or more `CONTINUE` cards, or a single card when the string fits in 68 characters.
`comment` is attached to the final card. Round-trips through `getLongString`.

```zig
pub fn appendLongString(self: *Header, alloc: Allocator, name: []const u8, str: []const u8, comment_text: ?[]const u8) (HeaderError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L323)

### `Header.appendRaw`

Append a raw 80-byte card, used by builders that format their own card bytes.

```zig
pub fn appendRaw(self: *Header, alloc: Allocator, raw: *const [80]u8) (HeaderError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L330)

### `Header.ensureEnd`

Ensure the header ends with an `END` card (appending one if absent). Builders call this
before serialization.

```zig
pub fn ensureEnd(self: *Header, alloc: Allocator) (HeaderError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L336)

### `Header.update`

Update keyword `name`'s value (and comment): replace it in place if present, else insert
a new value card just before `END` — create-if-absent (FR-HDR-11). When `comment_text`
is null and the keyword exists, its current comment is preserved.

```zig
pub fn update(self: *Header, alloc: Allocator, name: []const u8, v: value.KeywordValue, comment_text: ?[]const u8) (HeaderError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L386)

### `Header.modify`

Replace an existing keyword's value in place, preserving its position (FR-HDR-11
modify-in-place). `error.KeywordNotFound` if absent.

```zig
pub fn modify(self: *Header, name: []const u8, v: value.KeywordValue, comment_text: ?[]const u8) (HeaderError || ValueError)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L417)

### `Header.insert`

Insert a pre-built card at position `index` (0-based).

```zig
pub fn insert(self: *Header, alloc: Allocator, index: usize, card: Card) Allocator.Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L428)

### `Header.delete`

Delete the first card named `name`. `error.KeywordNotFound` if absent. When the deleted
card holds a string value ending with the `&` continuation sentinel, its CONTINUE run is
removed with it (FR-HDR-8): leaving the run behind would orphan the CONTINUE cards as
garbage commentary that can splice onto a neighboring long string.
`zf_write_key_longstr`'s replace-if-present relies on this to not leak the old run.

```zig
pub fn delete(self: *Header, name: []const u8) ValueError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L437)

### `Header.rename`

Rename keyword `old` to `new`, preserving its value/comment and position. The new name
is normalized and validated (`error.BadKeywordName` on a bad alphabet). An allocator is
required because transitions to or from HIERARCH may rechunk a continued string.

```zig
pub fn rename(self: *Header, alloc: Allocator, old: []const u8, new: []const u8) (ValueError || HeaderError || errors.LimitError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L445)

### `Header.reserveSpace`

Reserve `n` blank cards just before `END` so later `update` calls can fill them in
place without rewriting following HDUs (FR-HDR-12, header-space pre-allocation).

```zig
pub fn reserveSpace(self: *Header, alloc: Allocator, n: usize) (HeaderError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L473)

### `Header.writeTo`

Serialize all cards into `writer` (80 bytes each), padding the header unit to a block
boundary with spaces (FR-IO-2). The header must already contain an `END` card.

```zig
pub fn writeTo(self: *const Header, writer: *block.BlockWriter) errors.IoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/header.zig#L484)

## `header_edit`

Transactional non-structural header edits over an allocator-owned staged clone.

```zig
pub const header_edit = @import("header/edit.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L63)

### `header_edit.Value`

A borrowed value supplied by an edit. String storage belongs to the caller and only has to
remain live for the duration of `apply`; all generated cards contain their own bytes.

```zig
pub const Value = union { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L24)

#### `header_edit.Value.int`

_No API documentation comment._

```zig
int: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L25)

#### `header_edit.Value.float`

_No API documentation comment._

```zig
float: f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L26)

#### `header_edit.Value.complex_int`

_No API documentation comment._

```zig
complex_int: [2]i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L27)

#### `header_edit.Value.complex_float`

_No API documentation comment._

```zig
complex_float: [2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L28)

#### `header_edit.Value.logical`

_No API documentation comment._

```zig
logical: bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L29)

#### `header_edit.Value.string`

_No API documentation comment._

```zig
string: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L30)

#### `header_edit.Value.undefined`

_No API documentation comment._

```zig
undefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L31)

### `header_edit.Comment`

Comment policy for an upsert. `preserve` retains the first matching logical record's effective
comment and means no comment for a newly inserted key. `explicit = null` removes a comment;
`explicit = slice` replaces it (an empty slice is equivalent to no comment on serialization).

```zig
pub const Comment = union { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L49)

#### `header_edit.Comment.preserve`

_No API documentation comment._

```zig
preserve
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L50)

#### `header_edit.Comment.explicit`

_No API documentation comment._

```zig
explicit: ?[]const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L51)

### `header_edit.Upsert`

Borrowed key, value, and comment policy for one insert-or-update operation.

```zig
pub const Upsert = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L55)

#### `header_edit.Upsert.name`

_No API documentation comment._

```zig
name: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L56)

#### `header_edit.Upsert.value`

_No API documentation comment._

```zig
value: Value
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L57)

#### `header_edit.Upsert.comment`

_No API documentation comment._

```zig
comment: Comment = .preserve
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L58)

### `header_edit.Rename`

Borrowed source and destination names for one logical-key rename.

```zig
pub const Rename = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L62)

#### `header_edit.Rename.old`

_No API documentation comment._

```zig
old: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L63)

#### `header_edit.Rename.new`

_No API documentation comment._

```zig
new: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L64)

### `header_edit.Commentary`

One COMMENT, HISTORY, or blank commentary record to append.

```zig
pub const Commentary = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L68)

#### `header_edit.Commentary.keyword`

Must be `COMMENT`, `HISTORY`, or the empty keyword (case-insensitive).

```zig
keyword: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L70)

#### `header_edit.Commentary.text`

_No API documentation comment._

```zig
text: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L71)

### `header_edit.RawInsert`

Borrowed run of pre-parsed physical cards and its staged-header insertion point.

```zig
pub const RawInsert = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L75)

#### `header_edit.RawInsert.index`

Physical card index in the staged header. The run is inserted before the card at `index`;
`index == END` inserts immediately before END. Inserting after END is invalid.

```zig
index: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L78)

#### `header_edit.RawInsert.cards`

_No API documentation comment._

```zig
cards: []const [80]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L79)

### `header_edit.Edit`

One borrowed staged operation. Every slice is read only during `apply`.

```zig
pub const Edit = union { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L83)

#### `header_edit.Edit.upsert`

_No API documentation comment._

```zig
upsert: Upsert
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L84)

#### `header_edit.Edit.delete_first`

Delete the first logical record named by the payload; absence is `KeywordNotFound`.

```zig
delete_first: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L86)

#### `header_edit.Edit.delete_all`

Delete every logical record named by the payload; absence is a successful no-op.

```zig
delete_all: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L88)

#### `header_edit.Edit.rename`

_No API documentation comment._

```zig
rename: Rename
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L89)

#### `header_edit.Edit.append_commentary`

_No API documentation comment._

```zig
append_commentary: Commentary
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L90)

#### `header_edit.Edit.append_raw`

Append a parsed raw-card run immediately before END.

```zig
append_raw: []const [80]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L92)

#### `header_edit.Edit.insert_raw`

Insert a parsed raw-card run at a physical staged-header index.

```zig
insert_raw: RawInsert
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L94)

#### `header_edit.Edit.reserve_blanks`

Insert this many all-space reserved cards immediately before END.

```zig
reserve_blanks: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L96)

### `header_edit.ApplyError`

Errors that can arise while validating, allocating, or staging a header edit batch.

```zig
pub const ApplyError = errors.HeaderError || errors.HeaderEditError || errors.ValueError || errors.LimitError || Allocator.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L100)

#### `header_edit.ApplyError.NonAsciiInHeader`

_Error member._

```zig
error.NonAsciiInHeader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L24)

#### `header_edit.ApplyError.BadKeywordName`

_Error member._

```zig
error.BadKeywordName
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L25)

#### `header_edit.ApplyError.BadValueSyntax`

_Error member._

```zig
error.BadValueSyntax
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L26)

#### `header_edit.ApplyError.UnterminatedString`

_Error member._

```zig
error.UnterminatedString
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L27)

#### `header_edit.ApplyError.MissingEnd`

_Error member._

```zig
error.MissingEnd
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L28)

#### `header_edit.ApplyError.BadContinue`

_Error member._

```zig
error.BadContinue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L29)

#### `header_edit.ApplyError.CardOverflow`

_Error member._

```zig
error.CardOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L30)

#### `header_edit.ApplyError.StructuralKeyword`

_Error member._

```zig
error.StructuralKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L36)

#### `header_edit.ApplyError.InvalidHeaderOperation`

_Error member._

```zig
error.InvalidHeaderOperation
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L37)

#### `header_edit.ApplyError.TransactionConflict`

_Error member._

```zig
error.TransactionConflict
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L38)

#### `header_edit.ApplyError.BufferTooSmall`

_Error member._

```zig
error.BufferTooSmall
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L39)

#### `header_edit.ApplyError.WrongValueType`

_Error member._

```zig
error.WrongValueType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L46)

#### `header_edit.ApplyError.ValueUndefined`

_Error member._

```zig
error.ValueUndefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L47)

#### `header_edit.ApplyError.KeywordNotFound`

_Error member._

```zig
error.KeywordNotFound
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L48)

#### `header_edit.ApplyError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `header_edit.apply`

Apply `edits` sequentially to an allocator-owned clone of `source`, using `kind` to distinguish
real layout keywords from context-inapplicable user metadata.

On success the caller owns the returned `Header` and must call `deinit(alloc)`. On any failure,
all staged storage is discarded and `source` remains byte-for-byte unchanged. The output always
has exactly one final END card, even when the input was missing END or contained duplicates.

```zig
pub fn apply(alloc: Allocator, source: *const Header, kind: HduKind, edits: []const Edit) ApplyError!Header
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L108)

### `header_edit.applyWithFailure`

Variant used by descriptor-based ABIs that need to report which sequential operation failed.
`failed_index` is set to `edits.len` until an operation returns an error.

```zig
pub fn applyWithFailure(alloc: Allocator, source: *const Header, kind: HduKind, edits: []const Edit, failed_index: *usize) ApplyError!Header
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L114)

### `header_edit.applyWithFailureAndLimits`

Limits-aware descriptor-ABI entry point. Resource ceilings are checked before cloning or
growing a card array, and the same limits are used by the one logical parse needed for a
layout-changing rename. The wrappers above use default resource limits.

```zig
pub fn applyWithFailureAndLimits(
    alloc: Allocator,
    source: *const Header,
    kind: HduKind,
    edits: []const Edit,
    limits: Limits,
    failed_index: *usize,
) ApplyError!Header
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L122)

### `header_edit.isStructural`

Whether `name` controls the layout or interpretation of an HDU of `kind`. Image-like HDUs may
carry table/compression-looking names as inert user metadata; those names remain protected on
table HDUs so an edit cannot invalidate column geometry or seed a partial compression
convention.

```zig
pub fn isStructural(name: []const u8, kind: HduKind) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/header/edit.zig#L251)

## `Fits`

The FITS file handle (open/create/navigate/build).

```zig
pub const Fits = fits_mod.Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L68)

Resolved declaration:

```zig
pub const Fits = struct { ... };
```

### `Fits.alloc`

_No API documentation comment._

```zig
alloc: Allocator
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L76)

### `Fits.dev`

_No API documentation comment._

```zig
dev: Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L77)

### `Fits.mode`

_No API documentation comment._

```zig
mode: Mode
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L78)

### `Fits.limits`

_No API documentation comment._

```zig
limits: Limits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L79)

### `Fits.diag`

_No API documentation comment._

```zig
diag: ?*Diagnostics
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L80)

### `Fits.checksum_on_close`

_No API documentation comment._

```zig
checksum_on_close: bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L81)

### `Fits.hdus`

Lazily-scanned HDUs; each is individually allocated for pointer stability (§10.3).

```zig
hdus: std.ArrayList(*Hdu) = .empty
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L83)

### `Fits.chdu`

Current-HDU index (0-based; renamed from `current` to avoid a field/method collision).

```zig
chdu: usize = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L85)

### `Fits.reader`

_No API documentation comment._

```zig
reader: block.BlockReader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L86)

### `Fits.scan_off`

Byte offset where the next unscanned HDU begins.

```zig
scan_off: u64 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L88)

### `Fits.fully_scanned`

_No API documentation comment._

```zig
fully_scanned: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L89)

### `Fits.owns_device`

Whether `deinit` closes the device (true when the handle created it, e.g. `openFile`).

```zig
owns_device: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L91)

### `Fits.backing_mem`

Heap-allocated in-memory device that backs a transparently-decompressed (`*.fits.gz`)
handle (FR-RMT-2). When set, `deinit` frees both it and its buffer; the `Device` view
stored in `dev` points into it.

```zig
backing_mem: ?*MemoryDevice = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L95)

### `Fits.checksum_hook`

Hook registered by the checksum module; invoked by `flush` when `checksum_on_close`.

```zig
checksum_hook: ?*const fn (*Fits) FitsError!void = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L97)

### `Fits.open`

Open an existing FITS file over `dev`. Parses HDU 1 eagerly; further HDUs are scanned
on demand (§10.3). A read-only device makes write operations `error.NotWritable`.

```zig
pub fn open(alloc: Allocator, dev: Device, mode: Mode, opts: OpenOpts) FitsError!Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L101)

### `Fits.create`

Create a new (empty) FITS file over `dev`. Build HDUs with `appendImageHdu` etc.

```zig
pub fn create(alloc: Allocator, dev: Device, opts: OpenOpts) FitsError!Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L113)

### `Fits.openFile`

Open an on-disk file by path (the handle owns and closes the device). A `*.gz` path is
transparently decompressed in memory and opened read-only (FR-RMT-2); a non-gzip path
opens the file directly. Creating into a `*.gz` path is rejected (`error.NotWritable`):
build the file uncompressed, then `saveGzipFile`.

```zig
pub fn openFile(alloc: Allocator, path: []const u8, mode: Mode, opts: OpenOpts) FitsError!Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L129)

### `Fits.createFile`

Create a new on-disk file by path (the handle owns and closes the device).

```zig
pub fn createFile(alloc: Allocator, path: []const u8, opts: OpenOpts) FitsError!Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L150)

### `Fits.createFileHandle`

Create over a caller-owned empty blocking read/write regular file. The handle owns
only its device wrapper; the caller keeps the native OS handle open through deinit.

```zig
pub fn createFileHandle(alloc: Allocator, native_handle: usize, opts: OpenOpts) FitsError!Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L156)

### `Fits.openGzip`

Open a whole-file gzip-compressed FITS image already in memory (`compressed` holds the raw
`*.fits.gz` bytes): inflate it into a fresh in-memory device the handle owns and open it
read-only (FR-RMT-2). A corrupt/truncated container is reported as `error.ReadFailed` and a
payload that inflates past `opts.limits.max_open_alloc` as `error.LimitExceeded`
(NFR-SAFE-1). The handle owns the decompression buffer and frees it on `deinit`.

```zig
pub fn openGzip(alloc: Allocator, compressed: []const u8, opts: OpenOpts) FitsError!Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L170)

### `Fits.saveGzipFile`

Export this handle's current on-device bytes as a whole-file gzip stream written to `path`
(the `*.fits.gz` save side of FR-RMT-2). The device is read in full, gzip-compressed, and
written to a freshly created file; the handle itself is unchanged. Sizes above
`self.limits.max_open_alloc` are rejected with `error.LimitExceeded` (NFR-SAFE-1).

```zig
pub fn saveGzipFile(self: *Fits, path: []const u8) FitsError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L201)

### `Fits.deinit`

Release all resources. Closes the device if the handle created it.

```zig
pub fn deinit(self: *Fits) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L230)

### `Fits.hduCount`

Total number of HDUs (forces a full scan) (FR-HDU-1).

```zig
pub fn hduCount(self: *Fits) FitsError!usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L315)

### `Fits.select`

Select HDU `n` (1-based) as the current HDU and return it (FR-HDU-3).

```zig
pub fn select(self: *Fits, n: usize) FitsError!*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L321)

### `Fits.move`

Move the current HDU by `delta` (relative navigation) and return it.

```zig
pub fn move(self: *Fits, delta: isize) FitsError!*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L330)

### `Fits.selectByName`

Select the first extension whose `EXTNAME` matches `extname` (case-insensitive) and,
if `extver` is given, whose `EXTVER` matches (FR-HDU-3).

```zig
pub fn selectByName(self: *Fits, extname: []const u8, extver: ?i64) FitsError!*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L339)

### `Fits.current`

The current HDU (CHDU). Valid after `open` (HDU 1) or any navigation/append.

```zig
pub fn current(self: *Fits) *Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L357)

### `Fits.appendHdu`

Append a caller-built HDU: write `header_in` (ownership transferred) after all existing
HDUs, validate it, reserve and zero-fill its data unit, make it current, and return the
`*Hdu`. The header must carry the mandatory keywords for its kind (e.g. `XTENSION`,
`NAXISn`, `PCOUNT`, `GCOUNT`, `TFIELDS` for a table); `END` is appended if absent. This
is the general programmatic-builder primitive (FR-HDU-4, FR-TPL-2) that the typed
`appendImageHdu` and the table builders use.

```zig
pub fn appendHdu(self: *Fits, header_in: Header) FitsError!*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L369)

### `Fits.appendImageHdu`

Append a programmatically-built image HDU (primary if the file is empty, else an
`IMAGE` extension). Pixels are written via the image view (`image.zig`). The primary,
complete image-construction path — no template required (FR-TPL-2).

```zig
pub fn appendImageHdu(self: *Fits, spec: ImageSpec) FitsError!*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L433)

### `Fits.resizeHduData`

Resize the data unit of `hdu` to `new_data_bytes`, shifting all following HDUs and
re-aligning to 2880-byte blocks; zero-fills any growth (the FITS data fill, §3.3.2). The
header keywords are NOT touched (the caller updates `NAXISn` etc. and may pair this with
`rewriteHeaderInPlace`). Updates the in-memory offsets of moved HDUs and `scan_off`, and
re-inits the block reader (FR-HDU-4).

```zig
pub fn resizeHduData(self: *Fits, hdu: *Hdu, new_data_bytes: u64) FitsError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L581)

### `Fits.refreshGeometry`

Recompute `hdu`.{bitpix,naxis,axes,pcount,gcount,data_bytes} from its CURRENT header
(after structural keywords were mutated) WITHOUT moving bytes. Returns the new data byte
count (§4.4.1.1). Pair with `resizeHduData`/`rewriteHeaderInPlace` to commit the change.

```zig
pub fn refreshGeometry(self: *Fits, hdu: *Hdu) FitsError!u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L610)

### `Fits.rewriteHeaderInPlace`

Re-serialize `hdu`'s (possibly card-count-changed) header in place: re-align the header
block count, shift following HDUs, recompute `data_off`, then — if the geometry implied by
the new header changed the data size — re-align the data too. Call after editing
structural keywords (`NAXISn`/`TFORM`/`TFIELDS`/`BITPIX`). Re-inits the block reader.

```zig
pub fn rewriteHeaderInPlace(self: *Fits, hdu: *Hdu) FitsError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L671)

### `Fits.replaceStructuralHeaderInPlace`

Commit a staged structural header and its geometry. Preparation errors leave the
live HDU and device unchanged. On success `staged` owns the former header. Physical
I/O failures receive best-effort rollback; this is not a journaled transaction.

```zig
pub fn replaceStructuralHeaderInPlace(self: *Fits, hdu: *Hdu, staged: *Header) FitsError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L682)

### `Fits.replaceHeaderInPlace`

Commit a fully staged, non-structural replacement header with one serialization and at
most one following-tail move. On success `staged` receives the former live header (the
caller must deinit it) and the HDU owns the staged cards. On any failure detected before
device mutation, both values are untouched. Same-block write failures restore the saved
header bytes; a completed block-count shift is best-effort reversed before returning.

This deliberately does not recompute image/table geometry. Callers must reject edits to
geometry-defining keywords before entering this method; structural builders continue to
use `rewriteHeaderInPlace`.

```zig
pub fn replaceHeaderInPlace(self: *Fits, hdu: *Hdu, staged: *Header) FitsError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L795)

### `Fits.deleteHdu`

Delete HDU `n` (1-based): shift the tail down over its bytes, drop and free it, and fix the
offsets/CHDU of everything that followed. Refuses to delete the primary (FITS requires one)
with `error.WrongHduType` (FR-HDU-4).

```zig
pub fn deleteHdu(self: *Fits, n: usize) FitsError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L861)

### `Fits.copyHdu`

Copy HDU `src_n` (1-based) and append the duplicate after the last HDU; returns the new
`*Hdu`. The on-disk bytes are an exact copy (FR-HDU-4). Note the duplicate is appended as
an extension, so copying the primary (which carries `SIMPLE`, not `XTENSION`) is rejected
when the copy is parsed.

```zig
pub fn copyHdu(self: *Fits, src_n: usize) FitsError!*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L889)

### `Fits.flush`

Flush buffered writes to the device, optionally updating checksums first (FR-SUM-3).

```zig
pub fn flush(self: *Fits) FitsError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L949)

### `Fits.device`

The device underlying this handle (for low-level access, e.g. checksum computation).

```zig
pub fn device(self: *Fits) Device
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L957)

## `Mode`

Open mode for a file handle.

```zig
pub const Mode = fits_mod.Mode
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L70)

Resolved declaration:

```zig
pub const Mode = enum { ... };
```

### `Mode.read_only`

_No API documentation comment._

```zig
read_only
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L54)

### `Mode.read_write`

_No API documentation comment._

```zig
read_write
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L54)

### `Mode.create`

_No API documentation comment._

```zig
create
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L54)

## `OpenOpts`

Options for `open`/`create`.

```zig
pub const OpenOpts = fits_mod.OpenOpts
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L72)

Resolved declaration:

```zig
pub const OpenOpts = struct { ... };
```

### `OpenOpts.diag`

Optional diagnostics sink for the most-recent failure (FR-ERR-3).

```zig
diag: ?*Diagnostics = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L59)

### `OpenOpts.limits`

Resource limits (NFR-SAFE-1).

```zig
limits: Limits = .{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L61)

### `OpenOpts.checksum_on_close`

Update `CHECKSUM`/`DATASUM` automatically on `flush`/`deinit` (FR-SUM-3).

```zig
checksum_on_close: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L63)

## `ImageSpec`

Specification for a programmatically-built image HDU (FR-TPL-2).

```zig
pub const ImageSpec = fits_mod.ImageSpec
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L74)

Resolved declaration:

```zig
pub const ImageSpec = struct { ... };
```

### `ImageSpec.bitpix`

`BITPIX`: 8, 16, 32, 64, -32, or -64.

```zig
bitpix: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L69)

### `ImageSpec.axes`

Per-axis lengths (most-rapidly-varying first); `len` is `NAXIS` (0–999).

```zig
axes: []const u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fits.zig#L71)

## `Hdu`

One Header/Data Unit (FR-HDU-1/2).

```zig
pub const Hdu = @import("hdu.zig").Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L76)

Resolved declaration:

```zig
pub const Hdu = struct { ... };
```

### `Hdu.kind`

_No API documentation comment._

```zig
kind: HduKind
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L37)

### `Hdu.header`

_No API documentation comment._

```zig
header: Header
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L38)

### `Hdu.header_revision`

Monotonic in-process generation of the logical header. Snapshot callers use this to
detect a mutation between their capacity query and fill calls. It is deliberately not
serialized into the FITS file and starts at one for every newly scanned/built HDU.

```zig
header_revision: u64 = 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L42)

### `Hdu.header_off`

Byte offset of this HDU's first header card.

```zig
header_off: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L44)

### `Hdu.data_off`

Byte offset of the data unit (first byte after the padded header).

```zig
data_off: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L46)

### `Hdu.data_bytes`

Logical data length in bytes (pre-padding; checksums use the padded length, §16).

```zig
data_bytes: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L48)

### `Hdu.bitpix`

`BITPIX` (0 if not applicable).

```zig
bitpix: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L50)

### `Hdu.naxis`

`NAXIS` (0–999).

```zig
naxis: u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L52)

### `Hdu.axes`

Per-axis lengths `NAXISn` (owned; length == `naxis`).

```zig
axes: []u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L54)

### `Hdu.pcount`

`PCOUNT` (heap/parameter count; 0 for a plain image).

```zig
pcount: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L56)

### `Hdu.gcount`

`GCOUNT` (group count; 1 for a plain image).

```zig
gcount: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L58)

### `Hdu.bumpHeaderRevision`

Advance the in-process logical-header generation, reserving zero as an invalid/sentinel
value for foreign callers. Call this as soon as an in-memory header mutation becomes
externally observable, including an error path that leaves changed cards behind.

```zig
pub fn bumpHeaderRevision(self: *Hdu) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L63)

### `Hdu.init`

Build an `Hdu` from an already-parsed `header` located at `header_off`, where the
header occupied `cards_consumed` cards. Detects the kind, validates mandatory keywords,
computes the data geometry (validated against `lim`), and derives `data_off`. Takes
ownership of `header` (frees it on `deinit`).

```zig
pub fn init(
        alloc: Allocator,
        header: Header,
        is_primary: bool,
        header_off: u64,
        cards_consumed: u64,
        lim: Limits,
    ) (StructError || errors.ConvError || errors.ValueError || errors.HeaderError || errors.LimitError || Allocator.Error)!Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L72)

### `Hdu.deinit`

Release the parsed axis list and header owned by this HDU.

```zig
pub fn deinit(self: *Hdu, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L105)

### `Hdu.totalBytes`

Total bytes occupied by this HDU on disk (padded header + padded data).

```zig
pub fn totalBytes(self: *const Hdu) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L111)

### `Hdu.nextOff`

Byte offset of the HDU following this one.

```zig
pub fn nextOff(self: *const Hdu) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L119)

### `Hdu.elemBytes`

Bytes per pixel/element, `|BITPIX|/8`.

```zig
pub fn elemBytes(self: *const Hdu) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L127)

### `Hdu.recomputeGeometry`

Recompute `bitpix`/`naxis`/`axes`/`pcount`/`gcount`/`data_bytes` from the HDU's CURRENT
header — used after structural keywords (`BITPIX`/`NAXIS`/`NAXISn`/`PCOUNT`/`GCOUNT`) were
mutated in place — WITHOUT touching the kind or any byte offset (§4.4.1.1).

Atomic: the new geometry is computed into locals and committed only once every field
validates, so on ANY failure (bad BITPIX, missing NAXISn, over-limit product, …) the HDU is
left exactly as it was. This preserves the `naxis == axes.len` invariant every image path
relies on — a torn `naxis>0, axes.len==0` state (the old behavior) OOB-indexed the empty
`axes` slice in `ImageView.section()`.

```zig
pub fn recomputeGeometry(self: *Hdu, alloc: Allocator, lim: Limits) (StructError || errors.ConvError || errors.ValueError || errors.HeaderError || errors.LimitError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L141)

## `HduKind`

The kind of an HDU.

```zig
pub const HduKind = @import("hdu.zig").HduKind
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L78)

Resolved declaration:

```zig
pub const HduKind = enum { ... };
```

### `HduKind.primary`

_No API documentation comment._

```zig
primary
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L21)

### `HduKind.image`

_No API documentation comment._

```zig
image
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L22)

### `HduKind.ascii_table`

_No API documentation comment._

```zig
ascii_table
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L23)

### `HduKind.binary_table`

_No API documentation comment._

```zig
binary_table
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L24)

### `HduKind.random_groups`

_No API documentation comment._

```zig
random_groups
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L25)

### `HduKind.isImageLike`

Whether this kind carries an image-like data array (primary, IMAGE, random groups).

```zig
pub fn isImageLike(self: HduKind) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/hdu.zig#L28)

## `open`

Open an existing FITS file over a device (FR-HDU-1).

```zig
pub const open = Fits.open
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L81)

Resolved declaration:

```zig
pub fn open(alloc: Allocator, dev: Device, mode: Mode, opts: OpenOpts) FitsError!Fits
```

## `create`

Create a new FITS file over a device.

```zig
pub const create = Fits.create
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L83)

Resolved declaration:

```zig
pub fn create(alloc: Allocator, dev: Device, opts: OpenOpts) FitsError!Fits
```

## `openFile`

Open an on-disk FITS file by path (the handle owns the device). A `*.gz` path is
transparently decompressed (FR-RMT-2).

```zig
pub const openFile = Fits.openFile
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L86)

Resolved declaration:

```zig
pub fn openFile(alloc: Allocator, path: []const u8, mode: Mode, opts: OpenOpts) FitsError!Fits
```

## `openGzip`

Open a whole-file gzip-compressed FITS image already in memory (FR-RMT-2).

```zig
pub const openGzip = Fits.openGzip
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L88)

Resolved declaration:

```zig
pub fn openGzip(alloc: Allocator, compressed: []const u8, opts: OpenOpts) FitsError!Fits
```

## `createFile`

Create a new on-disk FITS file by path.

```zig
pub const createFile = Fits.createFile
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L90)

Resolved declaration:

```zig
pub fn createFile(alloc: Allocator, path: []const u8, opts: OpenOpts) FitsError!Fits
```

## `ImageView`

A typed view over an HDU's image data array (FR-IMG-*).

```zig
pub const ImageView = image_mod.ImageView
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L95)

Resolved declaration:

```zig
pub const ImageView = struct { ... };
```

### `ImageView.fits`

_No API documentation comment._

```zig
fits: *Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L71)

### `ImageView.hdu`

_No API documentation comment._

```zig
hdu: *Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L72)

### `ImageView.of`

Wrap an image-like HDU (primary, IMAGE, or random groups) — or a tile-compressed image,
a `BINTABLE` carrying `ZIMAGE = T` (§10.1, design §17.1), so callers use one image API
regardless of compression. A compressed view decodes transparently through `TiledImage` on
`readAll`. `error.WrongHduType` for any other table HDU.

```zig
pub fn of(fits: *Fits, hdu: *Hdu) errors.StructError!ImageView
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L78)

### `ImageView.isCompressed`

Whether this view wraps a tile-compressed image (`ZIMAGE = T` `BINTABLE`). Such a view
reports its *uncompressed* geometry from the `Z*` keywords and decodes through `TiledImage`.

```zig
pub fn isCompressed(self: *const ImageView) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L88)

### `ImageView.append`

Append a new image HDU to `fits` and return a view over it (FR-TPL-2 convenience).

```zig
pub fn append(fits: *Fits, spec: @import("fits.zig").ImageSpec) (@import("fits.zig").FitsError)!ImageView
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L94)

### `ImageView.reshape`

Resize / redefine this image's data array in place (FR-IMG-10; §4.4.1.1, §3.3.2).

Rewrites the structural keywords `BITPIX`/`NAXIS`/`NAXISn` on the HDU's header to the
requested `new_bitpix` and `new_axes` (most-rapidly-varying first), then re-lands the new
geometry on disk through the Phase-1 file-handle API: the header block count is re-aligned,
the data unit is grown or shrunk to the new `|BITPIX|/8 · Π NAXISn` byte count, any growth
is zero-filled (the FITS data fill, §3.3.2), and every following HDU is shifted and has its
offsets patched. Surviving pixels keep their stored byte values; a `BITPIX` change therefore
*reinterprets* the bytes rather than converting them (use a fresh write to convert).

`new_bitpix` must be one of 8/16/32/64/-32/-64 (`error.BadBitpix`) and `new_axes.len`
must be ≤ 999 (`error.BadNaxis`). After a successful call the view is fully usable: its
`bitpix()`/`dims()`/`elementCount()` read the HDU's refreshed structural fields.

```zig
pub fn reshape(self: *ImageView, new_bitpix: i64, new_axes: []const u64) ImageError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L112)

### `ImageView.bitpix`

`BITPIX` of the underlying array. For a compressed view this is the *uncompressed* image
`ZBITPIX`, not the host `BINTABLE`'s `BITPIX = 8`.

```zig
pub fn bitpix(self: *const ImageView) i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L147)

### `ImageView.dims`

Per-axis sizes (most-rapidly-varying first). For a compressed view the uncompressed
dimensions live in `ZNAXISn`; use `TiledImage.dims` for the full per-axis vector. This getter
returns the host table's axes for a compressed HDU (it cannot synthesize a slice without
storage), so prefer `elementCount`/`TiledImage` when the HDU may be compressed.

```zig
pub fn dims(self: *const ImageView) []const u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L156)

### `ImageView.elementCount`

Total number of pixels (product of axes; 0 when `NAXIS == 0`). For a compressed view this is
the product of `ZNAXISn` (the uncompressed pixel count).

```zig
pub fn elementCount(self: *const ImageView) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L162)

### `ImageView.readAll`

Read the entire array into `out` (exactly `elementCount()` elements) (FR-IMG-3/9). A
tile-compressed view (`isCompressed`) decodes transparently through `TiledImage`, which
applies its own per-tile `ZSCALE`/`ZZERO` and `ZBLANK`; the `opts` scaling/sentinel overrides
apply only to the uncompressed path.

```zig
pub fn readAll(self: *ImageView, comptime T: type, out: []T, opts: ReadOpts(T)) ImageError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L203)

### `ImageView.readPixels`

Read `out.len` contiguous pixels starting at the N-D coordinate `first` (FR-IMG-3).

```zig
pub fn readPixels(self: *ImageView, comptime T: type, first: []const u64, out: []T, opts: ReadOpts(T)) ImageError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L219)

### `ImageView.writeAll`

Write the entire array from `in` (exactly `elementCount()` elements).

```zig
pub fn writeAll(self: *ImageView, comptime T: type, in: []const T, opts: WriteOpts(T)) ImageError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L231)

### `ImageView.writePixels`

Write `in.len` contiguous pixels starting at the N-D coordinate `first`.

```zig
pub fn writePixels(self: *ImageView, comptime T: type, first: []const u64, in: []const T, opts: WriteOpts(T)) ImageError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L239)

### `ImageView.readSection`

Read a rectangular section (`lower..=upper` inclusive per axis, optional per-axis
`stride`) into `out`, walking one innermost row at a time (FR-IMG-4). `out.len` must
equal the product of per-axis selected counts `(upper-lower)/stride + 1`.

```zig
pub fn readSection(self: *ImageView, comptime T: type, lower: []const u64, upper: []const u64, stride: ?[]const u64, out: []T, opts: ReadOpts(T)) ImageError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L251)

### `ImageView.writeSection`

Write a rectangular section (symmetric with `readSection`).

```zig
pub fn writeSection(self: *ImageView, comptime T: type, lower: []const u64, upper: []const u64, stride: ?[]const u64, in: []const T, opts: WriteOpts(T)) ImageError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L257)

## `Scaling`

Linear scaling state (BSCALE/BZERO/BLANK).

```zig
pub const Scaling = image_mod.Scaling
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L97)

Resolved declaration:

```zig
pub const Scaling = struct { ... };
```

### `Scaling.bscale`

_No API documentation comment._

```zig
bscale: f64 = 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L29)

### `Scaling.bzero`

_No API documentation comment._

```zig
bzero: f64 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L30)

### `Scaling.blank`

Integer null sentinel (raw, pre-scale), from `BLANK`.

```zig
blank: ?i64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L32)

### `Scaling.mode`

Whether scaling is applied (`apply`) or stored values are exposed unscaled (`raw`).

```zig
mode: enum { apply, raw } = .apply
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/image.zig#L34)

## `BinTable`

Binary-table column view (FR-BTB-*).

```zig
pub const BinTable = @import("table/binary.zig").BinTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L101)

Resolved declaration:

```zig
pub const BinTable = struct { ... };
```

### `BinTable.fits`

The owning file handle (provides the device and allocator).

```zig
fits: *Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L107)

### `BinTable.hdu`

The underlying binary-table HDU.

```zig
hdu: *Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L109)

### `BinTable.columns`

Owned, ordered column descriptors (length == `TFIELDS`).

```zig
columns: []Column
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L111)

### `BinTable.naxis1`

`NAXIS1`: row byte width.

```zig
naxis1: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L113)

### `BinTable.naxis2`

`NAXIS2`: number of rows.

```zig
naxis2: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L115)

### `BinTable.of`

Build a view over a `BINTABLE` HDU: validate the kind, parse every column's
`TFORMn`/`TTYPEn`/`TSCALn`/`TZEROn`/`TNULLn`/`TDIMn`, compute byte offsets, and check
that `NAXIS1` equals the sum of the field widths. `error.WrongHduType` for a non-table
HDU; `error.BadDimensions` when the field widths do not sum to `NAXIS1`.

```zig
pub fn of(fits: *Fits, hdu: *Hdu) OpenError!BinTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L121)

### `BinTable.deinit`

Release the owned column descriptors.

```zig
pub fn deinit(self: *BinTable, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L135)

### `BinTable.rowCount`

Number of rows (`NAXIS2`).

```zig
pub fn rowCount(self: *const BinTable) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L141)

### `BinTable.columnCount`

Number of columns (`TFIELDS`).

```zig
pub fn columnCount(self: *const BinTable) u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L146)

### `BinTable.columnByName`

Fill `out` with the 0-based indices of every column whose `TTYPEn` matches the wildcard
`pat` (case-insensitive, `*`/`?`/`#`), preserving column order (FR-UTL-4). Unnamed
columns never match. `out` is reset first; `out.overflow` flags truncation.

```zig
pub fn columnByName(self: *const BinTable, pat: []const u8, out: *Matches) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L153)

### `BinTable.resolve`

Resolve a `ColumnRef` to a 0-based column index. By index: `error.NoSuchColumn` when out
of range. By name (FR-UTL-4 contract): zero matches ⇒ `error.NoSuchColumn`, one ⇒ that
column, many ⇒ `error.AmbiguousColumn`.

```zig
pub fn resolve(self: *const BinTable, col: ColumnRef) errors.TableError!u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L165)

### `BinTable.readColumn`

Read `out.len / cellSlots` consecutive rows of `col` starting at `first_row`, converting
each stored value to `T` under the **bulk** policy (precision-losing widening is silent,
FR-CONV-1). `out.len` must be a whole multiple of the per-row element count (`repeat`,
or `2×repeat` for complex; bytes for `A`; bits for `X`).

```zig
pub fn readColumn(self: *BinTable, comptime T: type, col: ColumnRef, first_row: u64, out: []T, opts: ReadOpts(T)) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L187)

### `BinTable.readColumnStrided`

Read `nrows` consecutive cells directly into a caller-owned byte buffer. Each decoded
cell starts at `out[row * row_stride]`; elements inside a cell remain contiguous. The
destination may be byte-aligned (for example, a packed NumPy structured-array field).
`out` must cover `(nrows - 1) * row_stride + cellSlots * @sizeOf(T)` bytes.

```zig
pub fn readColumnStrided(self: *BinTable, comptime T: type, col: ColumnRef, first_row: u64, nrows: u64, out: []u8, row_stride: usize, opts: ReadOpts(T)) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L207)

### `BinTable.readColumnStrStrided`

Read fixed-width text cells into a row-strided byte destination. When
`normalize_nulpad` is set, trailing FITS spaces/NULs become NUL padding suitable for a
fixed-width byte-string array. `width` must equal the column's caller-visible slot count.

```zig
pub fn readColumnStrStrided(self: *BinTable, col: ColumnRef, first_row: u64, nrows: u64, out: []u8, width: usize, row_stride: usize, normalize_nulpad: bool) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L249)

### `BinTable.readCell`

Read the single cell at (`row`, `col`) into `out` under the **scalar** policy (precision
loss is `error.PrecisionLoss`, FR-CONV-1). `out.len` must equal the cell element count.

```zig
pub fn readCell(self: *BinTable, comptime T: type, col: ColumnRef, row: u64, out: []T, opts: ReadOpts(T)) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L265)

### `BinTable.writeColumn`

Write `in.len / cellSlots` consecutive rows of `col` starting at `first_row`, converting
each `T` to the stored type under the **bulk** policy. `error.NotWritable` on a
read-only handle.

```zig
pub fn writeColumn(self: *BinTable, comptime T: type, col: ColumnRef, first_row: u64, in: []const T, opts: WriteOpts(T)) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L276)

### `BinTable.writeCell`

Write the single cell at (`row`, `col`) from `in` under the **scalar** policy.
`in.len` must equal the cell element count. `error.NotWritable` on a read-only handle.

```zig
pub fn writeCell(self: *BinTable, comptime T: type, col: ColumnRef, row: u64, in: []const T, opts: WriteOpts(T)) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L334)

### `BinTable.readRowWindow`

Read complete consecutive rows into a caller-owned window.  This is primarily used by
the multi-column iterator so every bound column can be decoded from one physical read.

```zig
pub fn readRowWindow(self: *BinTable, first_row: u64, rows: usize, raw: []u8) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L345)

### `BinTable.writeRowWindow`

Write complete consecutive rows previously obtained with `readRowWindow`.

```zig
pub fn writeRowWindow(self: *BinTable, first_row: u64, rows: usize, raw: []const u8) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L355)

### `BinTable.decodeColumnWindow`

Decode one column from a complete-row window without touching the physical device.

```zig
pub fn decodeColumnWindow(self: *BinTable, comptime T: type, column_index: u16, rows: usize, raw: []u8, out: []T, opts: ReadOpts(T)) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L366)

### `BinTable.encodeColumnWindow`

Encode one column into a complete-row window without touching the physical device.

```zig
pub fn encodeColumnWindow(self: *BinTable, comptime T: type, column_index: u16, rows: usize, raw: []u8, in: []const T, opts: WriteOpts(T)) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L388)

### `BinTable.appendRows`

Append `n` empty (zero-filled) rows at the end of the table, growing the data unit by
`n×NAXIS1` and relocating the heap. `NAXIS2` is updated; `NAXIS1`/`TFIELDS` are unchanged.

```zig
pub fn appendRows(self: *BinTable, n: u64) OpenError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L424)

### `BinTable.insertRows`

Insert `n` empty (zero-filled) rows so that the first new row has index `before_row`
(0-based); existing rows at and after `before_row` shift up by `n`. `before_row` may equal
the current row count (append). `error.RowOutOfRange` otherwise.

```zig
pub fn insertRows(self: *BinTable, before_row: u64, n: u64) OpenError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L431)

### `BinTable.deleteRows`

Delete `n` rows starting at `first_row` (0-based); trailing rows shift down and the data
unit shrinks by `n×NAXIS1`. `error.RowOutOfRange` if the range is out of bounds.

```zig
pub fn deleteRows(self: *BinTable, first_row: u64, n: u64) OpenError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L462)

### `BinTable.copyRows`

Copy `n` rows starting at `src_first` over the `n` rows starting at `dest_first` (both
0-based, in the same table). The row count is unchanged; the byte ranges may overlap.
`error.RowOutOfRange` if either range is out of bounds.

```zig
pub fn copyRows(self: *BinTable, src_first: u64, n: u64, dest_first: u64) OpenError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L494)

### `BinTable.appendColumn`

Append a new column described by `tform` (and optional `ttype` name) after the last
column. Every row is re-strided to the wider `NAXIS1` (the new cells are zero-filled),
`TFIELDS`/`NAXIS1` are bumped, and the heap is relocated. Returns the new column's
0-based index.

```zig
pub fn appendColumn(self: *BinTable, alloc: Allocator, tform: []const u8, ttype: ?[]const u8) OpenError!u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L513)

### `BinTable.insertColumn`

Insert a new column described by `tform` (and optional `ttype`) at 0-based position `at`;
existing columns at and after `at` shift up by one (their `TFORMn`/`TTYPEn`/`TUNITn`/
`TSCALn`/`TZEROn`/`TNULLn`/`TDISPn`/`TDIMn` keywords are renumbered). Every row is
re-strided to the wider layout with the new cell zero-filled. `error.NoSuchColumn` if
`at` exceeds the current column count.

```zig
pub fn insertColumn(self: *BinTable, alloc: Allocator, at: u16, tform: []const u8, ttype: ?[]const u8) OpenError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L524)

### `BinTable.deleteColumn`

Delete column `col` (0-based): its per-column keywords are removed, the higher columns are
renumbered down, every row is re-strided to the narrower `NAXIS1`, and the heap is
relocated. `error.NoSuchColumn` if `col` is out of range.

```zig
pub fn deleteColumn(self: *BinTable, col: u16) OpenError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L559)

### `BinTable.copyColumn`

Copy the stored bytes of fixed-width column `src` over column `dest` (both 0-based) for
every row, as a raw per-cell byte copy (no scaling). The two columns must have equal field
byte widths; P/Q descriptors require a heap-aware deep copy (`error.BadTform` otherwise).
`error.NoSuchColumn` if either index is out of range.

```zig
pub fn copyColumn(self: *BinTable, src: u16, dest: u16) OpenError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L588)

## `AsciiTable`

ASCII-table column view (FR-ATB-*).

```zig
pub const AsciiTable = @import("table/ascii.zig").AsciiTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L103)

Resolved declaration:

```zig
pub const AsciiTable = struct { ... };
```

### `AsciiTable.fits`

_No API documentation comment._

```zig
fits: *Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L94)

### `AsciiTable.hdu`

_No API documentation comment._

```zig
hdu: *Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L95)

### `AsciiTable.columns`

Parsed columns (length == `TFIELDS`), owned; freed by `deinit`.

```zig
columns: []AsciiColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L97)

### `AsciiTable.naxis1`

`NAXIS1`: row width in bytes.

```zig
naxis1: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L99)

### `AsciiTable.naxis2`

`NAXIS2`: row count.

```zig
naxis2: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L101)

### `AsciiTable.of`

Wrap an `XTENSION='TABLE'` HDU, parsing per-column metadata
(`TBCOLn`/`TFORMn`/`TTYPEn`/`TUNITn`/`TSCALn`/`TZEROn`/`TNULLn`).

`error.WrongHduType` if the HDU is not an ASCII table; `error.MissingRequiredKeyword`
if a mandatory `TBCOLn`/`TFORMn` is absent; `error.BadTform` for a malformed `TFORMn`;
`error.BadTbcol` if `TBCOLn-1 + width` exceeds `NAXIS1` (gaps below `NAXIS1` are legal).

```zig
pub fn of(fits: *Fits, hdu: *Hdu) Error!AsciiTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L109)

### `AsciiTable.deinit`

Release the parsed columns (their names/units/null strings and the column slice).

```zig
pub fn deinit(self: *AsciiTable, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L186)

### `AsciiTable.rowCount`

Number of rows (`NAXIS2`).

```zig
pub fn rowCount(self: *const AsciiTable) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L193)

### `AsciiTable.columnCount`

Number of columns (`TFIELDS`).

```zig
pub fn columnCount(self: *const AsciiTable) u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L198)

### `AsciiTable.columnByName`

Fill `out` with the 0-based indices of every column whose `TTYPEn` name matches the
case-insensitive wildcard `pat` (`*`/`?`/`#`). `out` is reset first; columns without a
name are skipped. The result contract of `FR-UTL-4` is read off `out` (`len == 0` none,
`len == 1` unique, ordered list otherwise).

```zig
pub fn columnByName(self: *const AsciiTable, pat: []const u8, out: *Matches) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L206)

### `AsciiTable.readCell`

Read one numeric cell at `row` (0-based) from column `col`, converted to `T` (an int or
float) under the scalar conversion policy with `TSCALn`/`TZEROn` applied. Returns `null`
when the field is blank or equals the column's `TNULLn`. `error.WrongValueType` for a
character (`Aw`) column — use `readCellStr` for those.

```zig
pub fn readCell(self: *AsciiTable, comptime T: type, col: ColumnRef, row: u64) Error!?T
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L218)

### `AsciiTable.writeCell`

Write one numeric cell at `row` (0-based) into column `col` from a value of type `T`.
`TSCALn`/`TZEROn` are inverted before formatting. A `null` value writes the column's
`TNULLn` string (or blanks if none). The formatted text must fit the field width, else
`error.Overflow`. `error.WrongValueType` for a character column — use `writeCellStr`.
`error.NotWritable` on a read-only handle or device.

```zig
pub fn writeCell(self: *AsciiTable, comptime T: type, col: ColumnRef, row: u64, value: ?T) Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L228)

### `AsciiTable.readColumn`

Read a contiguous run of `out.len` numeric cells starting at `first_row` into `out`
(each element `null` for a blank/`TNULLn` field). Uses bulk conversion (precision-losing
widening is silent, FR-CONV-1). `error.RowOutOfRange` if the run extends past `NAXIS2`.

```zig
pub fn readColumn(self: *AsciiTable, comptime T: type, col: ColumnRef, first_row: u64, out: []?T) Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L237)

### `AsciiTable.readColumnStrided`

Read `nrows` numeric cells directly into a caller-owned row-strided byte buffer. Stores
use alignment 1 so packed structured-array fields are valid destinations. Blank and
`TNULLn` fields become `null_sentinel`, or NaN for floats and zero for integers.

```zig
pub fn readColumnStrided(self: *AsciiTable, comptime T: type, col: ColumnRef, first_row: u64, nrows: u64, out: []u8, row_stride: usize, null_sentinel: ?T) Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L268)

### `AsciiTable.readColumnStrStrided`

Read fixed-width formatted text into a row-strided byte destination. When
`normalize_nulpad` is set, trailing FITS spaces/NULs become NUL padding suitable for a
fixed-width byte-string array. `width` must equal the column's declared field width.

```zig
pub fn readColumnStrStrided(self: *AsciiTable, col: ColumnRef, first_row: u64, nrows: u64, out: []u8, width: usize, row_stride: usize, normalize_nulpad: bool) Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L308)

### `AsciiTable.writeColumn`

Write a contiguous run of numeric cells (symmetric with `readColumn`; bulk conversion).
A `null` element writes the column's `TNULLn` (or blanks). `error.RowOutOfRange` if the
run extends past `NAXIS2`; `error.Overflow` if any value overflows the field width.
`error.NotWritable` on a read-only handle or device.

```zig
pub fn writeColumn(self: *AsciiTable, comptime T: type, col: ColumnRef, first_row: u64, values: []const ?T) Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L346)

### `AsciiTable.readCellStr`

Read one cell at `row` as text into `out` (which must be at least `width` bytes). Returns
the trimmed field (a slice into `out`, trailing blanks/NULs removed), or `null` for a
blank/`TNULLn` field. Works for any column type (the raw formatted text is returned).
`error.Overflow` if `out` is smaller than the field width.

```zig
pub fn readCellStr(self: *AsciiTable, col: ColumnRef, row: u64, out: []u8) Error!?[]const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L387)

### `AsciiTable.writeCellStr`

Write one character (`Aw`) cell at `row` from `value`, left-justified and space-padded
to the field width. A `null` value writes the column's `TNULLn` (or blanks).
`error.WrongValueType` for a non-character column; `error.Overflow` if the text exceeds
the field width. `error.NotWritable` on a read-only handle or device.

```zig
pub fn writeCellStr(self: *AsciiTable, col: ColumnRef, row: u64, value: ?[]const u8) Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/ascii.zig#L402)

## `ColumnRef`

Column reference (by index or name) shared by the table views.

```zig
pub const ColumnRef = @import("table/binary.zig").ColumnRef
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L105)

Resolved declaration:

```zig
pub const ColumnRef = union { ... };
```

### `ColumnRef.index`

0-based column index.

```zig
index: u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L48)

### `ColumnRef.name`

Column name (matched against `TTYPEn`, case-insensitive, `*`/`?`/`#` wildcards).

```zig
name: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/binary.zig#L50)

## `heap`

Variable-length-array heap access (FR-VLA-*).

```zig
pub const heap = @import("table/heap.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L107)

### `heap.Descriptor`

A variable-length-array descriptor as stored in a table row: a **signed** element count and
a **signed** byte offset from the heap start (`THEAP`). Both are signed two's-complement on
disk; a negative value in either is rejected as `error.BadDescriptor` when followed.

```zig
pub const Descriptor = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L51)

#### `heap.Descriptor.len`

Number of array elements (for `bit` arrays, the number of bits; for complex arrays, the
number of complex values).

```zig
len: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L54)

#### `heap.Descriptor.off`

Byte offset of the payload from the start of the heap.

```zig
off: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L56)

### `heap.Width`

The descriptor width of a `P`/`Q` column.

```zig
pub const Width = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L60)

#### `heap.Width.p32`

`P`: a 32-bit descriptor (two `i32`, 8 bytes).

```zig
p32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L62)

#### `heap.Width.q64`

`Q`: a 64-bit descriptor (two `i64`, 16 bytes).

```zig
q64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L64)

#### `heap.Width.descBytes`

On-disk size of one descriptor in bytes.

```zig
pub fn descBytes(self: Width) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L67)

### `heap.VlaSpec`

The parsed shape of a VLA column: its element type, descriptor width, and optional declared
maximum element count `(emax)`.

```zig
pub const VlaSpec = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L77)

#### `heap.VlaSpec.elem`

Element type of the array payload (`t` in `rPt`).

```zig
elem: BinaryType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L79)

#### `heap.VlaSpec.width`

Descriptor width (`P` ⇒ `.p32`, `Q` ⇒ `.q64`).

```zig
width: Width
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L81)

#### `heap.VlaSpec.emax`

Declared maximum element count `(emax)`, or `null` if unspecified.

```zig
emax: ?u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L83)

#### `heap.VlaSpec.of`

Extract the `VlaSpec` of `column`. `error.BadDescriptor` if the column is not a `P`/`Q`
column; `error.BadTform` if it is a descriptor column with no element type (e.g. `1P`).

```zig
pub fn of(column: *const Column) errors.TableError!VlaSpec
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L87)

### `heap.Extent`

A contiguous free region within the heap (offsets relative to the heap start).

```zig
pub const Extent = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L99)

#### `heap.Extent.off`

Byte offset from the heap start.

```zig
off: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L101)

#### `heap.Extent.len`

Length in bytes.

```zig
len: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L103)

### `heap.HeapGeometry`

Resolved heap geometry for a table (§14.2). All offsets are absolute file offsets except
`theap`/`gap`/`heap_size`, which are relative byte counts.

```zig
pub const HeapGeometry = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L113)

#### `heap.HeapGeometry.main`

`NAXIS1 × NAXIS2`, the main-table byte size.

```zig
main: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L115)

#### `heap.HeapGeometry.theap`

`THEAP`, the heap start measured from the data unit start.

```zig
theap: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L117)

#### `heap.HeapGeometry.gap`

`THEAP − main`, the gap between the main table and the heap.

```zig
gap: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L119)

#### `heap.HeapGeometry.heap_size`

`PCOUNT − gap`, the number of bytes available for heap data.

```zig
heap_size: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L121)

#### `heap.HeapGeometry.heap_abs_off`

Absolute file offset of the heap start (`data_off + THEAP`).

```zig
heap_abs_off: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L123)

#### `heap.HeapGeometry.data_abs_end`

Absolute file offset one past the end of the data unit (`data_off + data_bytes`).

```zig
data_abs_end: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L125)

### `heap.GeomError`

Errors from resolving heap geometry.

```zig
pub const GeomError = errors.TableError || errors.LimitError
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L129)

#### `heap.GeomError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `heap.GeomError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `heap.GeomError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `heap.GeomError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `heap.GeomError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `heap.GeomError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `heap.GeomError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `heap.GeomError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `heap.GeomError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `heap.GeomError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `heap.DescriptorError`

Errors from reading or writing a row descriptor.

```zig
pub const DescriptorError = errors.TableError || errors.IoError || errors.LimitError
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L132)

#### `heap.DescriptorError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `heap.DescriptorError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `heap.DescriptorError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `heap.DescriptorError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `heap.DescriptorError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `heap.DescriptorError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `heap.DescriptorError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `heap.DescriptorError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `heap.DescriptorError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `heap.DescriptorError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `heap.DescriptorError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `heap.DescriptorError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `heap.DescriptorError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `heap.DescriptorError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `heap.DescriptorError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `heap.DescriptorError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `heap.DescriptorError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `heap.DescriptorError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `heap.ReadError`

Errors from `readVlaCell`.

```zig
pub const ReadError = errors.TableError || errors.IoError || errors.ConvError ||
    errors.LimitError || Allocator.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L135)

#### `heap.ReadError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `heap.ReadError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `heap.ReadError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `heap.ReadError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `heap.ReadError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `heap.ReadError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `heap.ReadError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `heap.ReadError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `heap.ReadError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `heap.ReadError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `heap.ReadError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `heap.ReadError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `heap.ReadError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `heap.ReadError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `heap.ReadError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `heap.ReadError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `heap.ReadError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `heap.ReadError.Overflow`

_Error member._

```zig
error.Overflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L77)

#### `heap.ReadError.PrecisionLoss`

_Error member._

```zig
error.PrecisionLoss
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L78)

#### `heap.ReadError.NotRepresentable`

_Error member._

```zig
error.NotRepresentable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L79)

#### `heap.ReadError.NanToInt`

_Error member._

```zig
error.NanToInt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L80)

#### `heap.ReadError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `heap.LayoutError`

Errors from measuring a packed VLA column range. Layout measurement performs no value
conversion and no allocation: it validates descriptors and reports scalar-slot offsets.

```zig
pub const LayoutError = errors.TableError || errors.IoError || errors.LimitError
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L140)

#### `heap.LayoutError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `heap.LayoutError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `heap.LayoutError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `heap.LayoutError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `heap.LayoutError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `heap.LayoutError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `heap.LayoutError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `heap.LayoutError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `heap.LayoutError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `heap.LayoutError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `heap.LayoutError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `heap.LayoutError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `heap.LayoutError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `heap.LayoutError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `heap.LayoutError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `heap.LayoutError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `heap.LayoutError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `heap.LayoutError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `heap.ReadIntoError`

Errors from reading a packed VLA column range into caller-owned storage. Unlike
`ReadError`, this operation does not allocate.

```zig
pub const ReadIntoError = errors.TableError || errors.IoError || errors.ConvError ||
    errors.LimitError
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L144)

#### `heap.ReadIntoError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `heap.ReadIntoError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `heap.ReadIntoError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `heap.ReadIntoError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `heap.ReadIntoError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `heap.ReadIntoError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `heap.ReadIntoError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `heap.ReadIntoError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `heap.ReadIntoError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `heap.ReadIntoError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `heap.ReadIntoError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `heap.ReadIntoError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `heap.ReadIntoError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `heap.ReadIntoError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `heap.ReadIntoError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `heap.ReadIntoError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `heap.ReadIntoError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `heap.ReadIntoError.Overflow`

_Error member._

```zig
error.Overflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L77)

#### `heap.ReadIntoError.PrecisionLoss`

_Error member._

```zig
error.PrecisionLoss
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L78)

#### `heap.ReadIntoError.NotRepresentable`

_Error member._

```zig
error.NotRepresentable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L79)

#### `heap.ReadIntoError.NanToInt`

_Error member._

```zig
error.NanToInt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L80)

#### `heap.ReadIntoError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `heap.WriteError`

Errors from `writeVlaCell` / `freeVlaCell`.

```zig
pub const WriteError = errors.TableError || errors.IoError || errors.ConvError ||
    errors.LimitError || Allocator.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L148)

#### `heap.WriteError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `heap.WriteError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `heap.WriteError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `heap.WriteError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `heap.WriteError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `heap.WriteError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `heap.WriteError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `heap.WriteError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `heap.WriteError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `heap.WriteError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `heap.WriteError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `heap.WriteError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `heap.WriteError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `heap.WriteError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `heap.WriteError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `heap.WriteError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `heap.WriteError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `heap.WriteError.Overflow`

_Error member._

```zig
error.Overflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L77)

#### `heap.WriteError.PrecisionLoss`

_Error member._

```zig
error.PrecisionLoss
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L78)

#### `heap.WriteError.NotRepresentable`

_Error member._

```zig
error.NotRepresentable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L79)

#### `heap.WriteError.NanToInt`

_Error member._

```zig
error.NanToInt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L80)

#### `heap.WriteError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `heap.CompactError`

Errors from `HeapManager.compact`.

```zig
pub const CompactError = errors.TableError || errors.IoError || errors.LimitError ||
    Allocator.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L152)

#### `heap.CompactError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `heap.CompactError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `heap.CompactError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `heap.CompactError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `heap.CompactError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `heap.CompactError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `heap.CompactError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `heap.CompactError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `heap.CompactError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `heap.CompactError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `heap.CompactError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `heap.CompactError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `heap.CompactError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `heap.CompactError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `heap.CompactError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `heap.CompactError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `heap.CompactError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `heap.CompactError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `heap.ManagerInitError`

Errors from seeding a `HeapManager` from an existing table heap. Initialization validates and
reads every live VLA descriptor and temporarily allocates an extent list to establish a safe,
non-overlapping high-water mark.

```zig
pub const ManagerInitError = errors.TableError || errors.IoError || errors.LimitError ||
    Allocator.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L158)

#### `heap.ManagerInitError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `heap.ManagerInitError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `heap.ManagerInitError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `heap.ManagerInitError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `heap.ManagerInitError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `heap.ManagerInitError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `heap.ManagerInitError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `heap.ManagerInitError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `heap.ManagerInitError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `heap.ManagerInitError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `heap.ManagerInitError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `heap.ManagerInitError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `heap.ManagerInitError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `heap.ManagerInitError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `heap.ManagerInitError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `heap.ManagerInitError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `heap.ManagerInitError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `heap.ManagerInitError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `heap.heapGeometry`

Resolve the heap geometry of `table` from its HDU (`data_off`, `data_bytes`, `pcount`) and
the `THEAP` keyword. `THEAP` defaults to `NAXIS1×NAXIS2` and may not be smaller
(`error.BadTbcol`); a `THEAP` that would make the heap size negative is likewise
`error.BadTbcol`. All arithmetic is checked (`error.LimitExceeded` on overflow).

```zig
pub fn heapGeometry(table: *const BinTable) GeomError!HeapGeometry
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L228)

### `heap.decodeDescriptor`

Decode one already-read P/Q descriptor from its big-endian table-row bytes. This is the
I/O-free counterpart of `readDescriptor`, used by callers that fetch complete row windows.

```zig
pub fn decodeDescriptor(column: *const Column, raw: []const u8) errors.TableError!Descriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L306)

### `heap.readDescriptor`

Read the raw (unvalidated) descriptor stored at (`row`, `col`). `error.BadDescriptor` if the
column is not a `P`/`Q` column; `error.RowOutOfRange` if `row` is past `NAXIS2`.

```zig
pub fn readDescriptor(table: *BinTable, col: ColumnRef, row: u64) DescriptorError!Descriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L343)

### `heap.setDescriptor`

Write `desc` into the row descriptor at (`row`, `col`). For a `P` column the length and
offset must fit in `i32` (else `error.BadDescriptor`). `error.NotWritable` on a read-only
handle. This is a low-level primitive; prefer `writeVlaCell` for payload + descriptor.

```zig
pub fn setDescriptor(table: *BinTable, col: ColumnRef, row: u64, desc: Descriptor) DescriptorError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L351)

### `heap.CellPlan`

Validated shape and absolute location of one VLA heap payload.

```zig
pub const CellPlan = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L359)

#### `heap.CellPlan.len`

Logical FITS elements (complex values count once here).

```zig
len: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L361)

#### `heap.CellPlan.slots`

Caller-visible scalar slots (complex values count twice here).

```zig
slots: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L363)

#### `heap.CellPlan.bytes`

Stored payload bytes.

```zig
bytes: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L365)

#### `heap.CellPlan.abs`

Absolute payload offset. Null for an empty cell, whose descriptor offset is undefined.

```zig
abs: ?u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L367)

### `heap.ReadContext`

Operation-scoped VLA read state. Heap geometry is resolved once and device size is queried
lazily, at most once, when the first non-empty descriptor is followed.

```zig
pub const ReadContext = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L372)

#### `heap.ReadContext.table`

Table whose heap geometry and device size this context snapshots.

```zig
table: *const BinTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L374)

#### `heap.ReadContext.geom`

_No API documentation comment._

```zig
geom: HeapGeometry
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L375)

#### `heap.ReadContext.dev_size`

_No API documentation comment._

```zig
dev_size: ?u64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L376)

#### `heap.ReadContext.init`

Resolve immutable heap geometry for a sequence of descriptor plans.

```zig
pub fn init(table: *const BinTable) GeomError!ReadContext
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L379)

#### `heap.ReadContext.plan`

Validate an already-read descriptor and resolve its absolute payload span without reading
the heap. The returned plan can be carried directly into a later payload read.

```zig
pub fn plan(self: *ReadContext, spec: VlaSpec, desc: Descriptor) LayoutError!CellPlan
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L385)

#### `heap.ReadContext.planRaw`

Resolve an opaque raw payload such as a compressed tile stream. Raw streams retain heap,
byte, data-unit, and device bounds but are not caller-visible VLA element transfers, so
`max_vla_elems` does not apply to their encoded byte/word count.

```zig
pub fn planRaw(self: *ReadContext, spec: VlaSpec, desc: Descriptor) LayoutError!CellPlan
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L392)

### `heap.readVlaCell`

Read the variable-length array at (`row`, `col`) into a freshly allocated, owned `[]T`
(caller frees with `alloc`). The descriptor is followed into the heap and every value is
converted to `T` with `TSCALn`/`TZEROn` scaling applied under the bulk policy, exactly as
fixed columns (FR-VLA-3). For a complex element type the result holds `2×len` slots (real,
imaginary); for a `bit` array, `len` slots (one per bit); otherwise `len` slots.

`error.BadDescriptor` for a non-VLA column, a negative length/offset, or a payload that
escapes the heap / data unit / device; `error.BadTform` for a `P`/`Q` column without an
element type; `error.LimitExceeded` when the element count or byte length exceeds the
configured limits (checked before allocating).

```zig
pub fn readVlaCell(alloc: Allocator, table: *BinTable, col: ColumnRef, row: u64, comptime T: type) ReadError![]T
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L447)

### `heap.vlaColumnLayout`

Fill `offsets` with scalar-slot prefix sums for `offsets.len - 1` consecutive rows.
Complex values occupy two slots; empty rows repeat the prior offset. Rows are 0-based.

```zig
pub fn vlaColumnLayout(table: *BinTable, col: ColumnRef, first_row: u64, offsets: []u64) LayoutError!u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L463)

### `heap.readVlaColumnInto`

Read `nrows` consecutive VLA cells into one exactly-sized flat caller buffer without any
per-cell allocation. Descriptors are revalidated while reading; a grown descriptor can never
write beyond `out`, though preceding cells may already have been filled on failure.

```zig
pub fn readVlaColumnInto(
    comptime T: type,
    table: *BinTable,
    col: ColumnRef,
    first_row: u64,
    nrows: u64,
    out: []T,
) ReadIntoError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L486)

### `heap.writeVlaCell`

Write a variable-length array `in` into the heap at (`row`, `col`) and set the row
descriptor. Space is reserved through `mgr`; any extent previously referenced by this cell
is freed first so a rewrite reuses freed space and does not grow the heap unboundedly
(FR-VLA-4). Values are converted from `T` to the stored element type with inverse
`TSCALn`/`TZEROn` scaling under the bulk policy (FR-VLA-3). For a complex element type
`in.len` must be even (`2×len` real/imaginary slots).

`error.NotWritable` on a read-only handle; `error.HeapOverflow` when the heap has no room;
`error.LimitExceeded` when the element count or byte length exceeds the configured limits.

```zig
pub fn writeVlaCell(alloc: Allocator, table: *BinTable, mgr: *HeapManager, col: ColumnRef, row: u64, comptime T: type, in: []const T) WriteError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L542)

### `heap.writeVlaColumn`

Write `offsets.len - 1` consecutive VLA cells from one flat scalar buffer. Offsets are
zero-based scalar-slot prefix sums and must start at zero, be monotonic, and end at `in.len`.
Complex row spans must be even. Rows are 0-based.

All row/offset/limit/descriptor-width/conversion checks and a trial run of heap allocation are
completed before the first device write. Device failures retain the legacy non-transactional
behavior, but deterministic validation failures leave the file and logical manager state
unchanged.

```zig
pub fn writeVlaColumn(
    comptime T: type,
    alloc: Allocator,
    table: *BinTable,
    mgr: *HeapManager,
    col: ColumnRef,
    first_row: u64,
    offsets: []const u64,
    in: []const T,
) WriteError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L647)

### `heap.freeVlaCell`

Mark the variable-length cell at (`row`, `col`) empty: free its heap extent through `mgr`
and zero its descriptor. A subsequent `readVlaCell` returns an empty slice. `compact` will
then skip the cell. `error.NotWritable` on a read-only handle.

```zig
pub fn freeVlaCell(alloc: Allocator, table: *BinTable, mgr: *HeapManager, col: ColumnRef, row: u64) WriteError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L803)

### `heap.HeapManager`

Tracks byte allocation within the heap so rewritten variable cells reuse freed space and do
not grow the heap unboundedly (FR-VLA-4). A bump pointer (`top`) hands out fresh space up to
`capacity` (the heap size), and a free list holds released extents for reuse. Compaction
repacks the live payloads to the front of the heap and rewrites their descriptors.

Create one with `initForTable` and route every VLA write through
`writeVlaCell`/`writeVlaColumn`/`freeVlaCell` so the accounting matches the on-disk
descriptors.

```zig
pub const HeapManager = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L855)

#### `heap.HeapManager.free_list`

Released extents available for reuse (offsets relative to the heap start).

```zig
free_list: std.ArrayList(Extent) = .empty
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L857)

#### `heap.HeapManager.top`

Bump pointer: the first never-yet-allocated heap offset (the live high-water mark).

```zig
top: u64 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L859)

#### `heap.HeapManager.capacity`

Heap capacity in bytes (`PCOUNT − gap`); allocations beyond it are `error.HeapOverflow`.

```zig
capacity: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L861)

#### `heap.HeapManager.init`

A manager for a heap of `capacity` bytes (a freshly reserved, empty heap).

```zig
pub fn init(capacity: u64) HeapManager
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L864)

#### `heap.HeapManager.initForTable`

Seed a manager from `table`'s current heap. Every live VLA descriptor in every column is
validated, and `top` is placed at the greatest referenced payload end. Bytes below `top`
that are not referenced remain conservatively unavailable until explicitly freed or the
heap is compacted; trailing capacity remains available to bump allocation. An all-empty
freshly reserved table therefore still starts at zero.

```zig
pub fn initForTable(table: *const BinTable) ManagerInitError!HeapManager
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L873)

#### `heap.HeapManager.deinit`

Release the free list.

```zig
pub fn deinit(self: *HeapManager, gpa: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L914)

#### `heap.HeapManager.reset`

Reset to an empty heap (clears the free list and the bump pointer).

```zig
pub fn reset(self: *HeapManager) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L919)

#### `heap.HeapManager.alloc`

Reserve `bytes` and return the heap-relative offset. Reuses the smallest free extent that
fits (best-fit), else bumps `top`. `error.HeapOverflow` if there is no room within
`capacity`. A zero-byte request returns `top` without consuming space.

```zig
pub fn alloc(self: *HeapManager, bytes: u64) errors.TableError!u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L927)

#### `heap.HeapManager.free`

Return the extent `[off, off+bytes)` to the free list, coalescing with adjacent free
extents; if the result abuts `top`, the bump pointer is simply lowered (no list entry).
Needs an allocator because the free list may grow (the design sketch's infallible `free`
cannot be leak-safe without one).

```zig
pub fn free(self: *HeapManager, gpa: Allocator, off: u64, bytes: u64) Allocator.Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L957)

#### `heap.HeapManager.compact`

Compact the heap: repack every live VLA payload contiguously from the heap start, rewrite
the affected descriptors, drop the free list, and reset `top` to the packed size
(FR-VLA-4). Live cells are those with a positive descriptor length; empty/freed cells are
skipped.

On hostile input several descriptors may *alias* the same heap extent. Rows whose
`(src, len)` match exactly are de-aliased: the extent is moved once and all rows are
remapped to that single packed offset, so a relocation never reads bytes another row
already moved. The cumulative packed size is bounded against `heap_size` before every
move, so a forged set of overlapping distinct extents (whose double-counted bytes would
total more than the heap) is rejected with `error.BadDescriptor` instead of writing the
repacked payload past the data unit.

```zig
pub fn compact(self: *HeapManager, gpa: Allocator, table: *BinTable) CompactError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/heap.zig#L1026)

## `RandomGroups`

Random-groups structure access (FR-RG-*).

```zig
pub const RandomGroups = @import("groups.zig").RandomGroups
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L111)

Resolved declaration:

```zig
pub const RandomGroups = struct { ... };
```

### `RandomGroups.fits`

The owning file handle (provides the device and allocator).

```zig
fits: *Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L41)

### `RandomGroups.hdu`

The underlying random-groups HDU.

```zig
hdu: *Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L43)

### `RandomGroups.gcount`

`GCOUNT`: number of groups.

```zig
gcount: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L45)

### `RandomGroups.pcount`

`PCOUNT`: number of parameters preceding each group's data array.

```zig
pcount: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L47)

### `RandomGroups.group_axes`

Per-axis lengths of the group data array, `NAXIS2…NAXISn` (owned; empty when `NAXIS==1`).

```zig
group_axes: []u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L49)

### `RandomGroups.ptype`

Owned `PTYPEn` parameter names (length == `pcount`; an absent or non-string name is the
empty slice). Index `i` holds `PTYPE{i+1}`.

```zig
ptype: [][]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L52)

### `RandomGroups.pscal`

`PSCALn` per-parameter scales (length == `pcount`; default 1). Index `i` holds `PSCAL{i+1}`.

```zig
pscal: []f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L54)

### `RandomGroups.pzero`

`PZEROn` per-parameter zero offsets (length == `pcount`; default 0). Index `i` is `PZERO{i+1}`.

```zig
pzero: []f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L56)

### `RandomGroups.bscale`

`BSCALE` applied to the data array (default 1).

```zig
bscale: f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L58)

### `RandomGroups.bzero`

`BZERO` applied to the data array (default 0).

```zig
bzero: f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L60)

### `RandomGroups.elem_bytes`

`|BITPIX|/8`: bytes per stored element (parameters and data share the element width).

```zig
elem_bytes: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L62)

### `RandomGroups.data_elems`

Number of elements in one group's data array (product of `group_axes`; 1 when empty).

```zig
data_elems: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L64)

### `RandomGroups.stride_bytes`

Byte stride from one group to the next: `elem_bytes × (pcount + data_elems)`.

```zig
stride_bytes: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L66)

### `RandomGroups.of`

Build a view over a random-groups HDU: validate the kind, that `NAXIS1==0`, and that
`GROUPS==T`, compute the group geometry, confirm the declared data unit fits the device,
then read each parameter's `PTYPEn`/`PSCALn`/`PZEROn`. `error.WrongHduType` for a
non-random-groups HDU (or a missing `GROUPS=T`); `error.BadDimensions` when `NAXIS1!=0`;
`error.LimitExceeded` when the declared data exceeds the device length.

```zig
pub fn of(fits: *Fits, hdu: *Hdu) OpenError!RandomGroups
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L73)

### `RandomGroups.deinit`

Release the owned geometry and per-parameter metadata.

```zig
pub fn deinit(self: *RandomGroups, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L146)

### `RandomGroups.groupCount`

Number of groups (`GCOUNT`).

```zig
pub fn groupCount(self: *const RandomGroups) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L155)

### `RandomGroups.paramCount`

Number of parameters per group (`PCOUNT`).

```zig
pub fn paramCount(self: *const RandomGroups) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L160)

### `RandomGroups.readParams`

Read the `PCOUNT` parameters of group `group` (0-based) into `out` (exactly `pcount`
elements), with each parameter's `PSCALn`/`PZEROn` scaling applied (FR-RG-2).
`error.BadDimensions` for an out-of-range group or a wrong-length `out`.

Each `out[i]` is the raw value of parameter `i` — when two or more `PTYPEn` cards share a
name (§6.1.2, a parameter whose precision needs more than one element) the slots are
returned **un-summed**; the caller adds the like-named entries (identified via
`rg.ptype[]`) to recover the full-precision value.

```zig
pub fn readParams(self: *RandomGroups, comptime T: type, group: u64, out: []T) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L172)

### `RandomGroups.readGroup`

Read the data array of group `group` (0-based) into `out` (exactly `data_elems`
elements), with `BSCALE`/`BZERO` scaling applied (FR-RG-2). `error.BadDimensions` for an
out-of-range group or a wrong-length `out`.

```zig
pub fn readGroup(self: *RandomGroups, comptime T: type, group: u64, out: []T) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L190)

### `RandomGroups.writeParams`

Write the `PCOUNT` parameters of group `group` from `in` (exactly `pcount` elements),
inverting each parameter's `PSCALn`/`PZEROn` scaling (FR-RG-2 write `MAY`).
`error.NotWritable` on a read-only handle; `error.BadDimensions` as for `readParams`.

```zig
pub fn writeParams(self: *RandomGroups, comptime T: type, group: u64, in: []const T) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L208)

### `RandomGroups.writeGroup`

Write the data array of group `group` from `in` (exactly `data_elems` elements),
inverting `BSCALE`/`BZERO` scaling (FR-RG-2 write `MAY`). `error.NotWritable` on a
read-only handle; `error.BadDimensions` as for `readGroup`.

```zig
pub fn writeGroup(self: *RandomGroups, comptime T: type, group: u64, in: []const T) AccessError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/groups.zig#L227)

## `checksum`

DATASUM/CHECKSUM computation and verification (FR-SUM-*).

```zig
pub const checksum = @import("checksum.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L115)

### `checksum.Verify`

The three-way outcome of checking one integrity keyword (FR-SUM-2): the recomputed value
agreed (`match`), disagreed (`mismatch`), or the keyword was absent (`not_present`).

```zig
pub const Verify = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L46)

#### `checksum.Verify.match`

_No API documentation comment._

```zig
match
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L46)

#### `checksum.Verify.mismatch`

_No API documentation comment._

```zig
mismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L46)

#### `checksum.Verify.not_present`

_No API documentation comment._

```zig
not_present
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L46)

### `checksum.Report`

The result of `verify`: the `CHECKSUM` (`sum`) and `DATASUM` (`data`) outcomes.

```zig
pub const Report = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L49)

#### `checksum.Report.sum`

Outcome of the whole-HDU `CHECKSUM` test.

```zig
sum: Verify
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L51)

#### `checksum.Report.data`

Outcome of the data-unit `DATASUM` test.

```zig
data: Verify
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L53)

### `checksum.VerifyError`

Error set produced by `verify`. Reads the device and the integrity cards; mismatches are
reported through `Report`, not as errors. `ChecksumError` is included for signature
conformance with §16.

```zig
pub const VerifyError = errors.ChecksumError || errors.IoError || errors.ValueError ||
    errors.HeaderError || Allocator.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L59)

#### `checksum.VerifyError.ChecksumMismatch`

_Error member._

```zig
error.ChecksumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L85)

#### `checksum.VerifyError.DatasumMismatch`

_Error member._

```zig
error.DatasumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L86)

#### `checksum.VerifyError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `checksum.VerifyError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `checksum.VerifyError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `checksum.VerifyError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `checksum.VerifyError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `checksum.VerifyError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `checksum.VerifyError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `checksum.VerifyError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `checksum.VerifyError.WrongValueType`

_Error member._

```zig
error.WrongValueType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L46)

#### `checksum.VerifyError.ValueUndefined`

_Error member._

```zig
error.ValueUndefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L47)

#### `checksum.VerifyError.KeywordNotFound`

_Error member._

```zig
error.KeywordNotFound
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L48)

#### `checksum.VerifyError.NonAsciiInHeader`

_Error member._

```zig
error.NonAsciiInHeader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L24)

#### `checksum.VerifyError.BadKeywordName`

_Error member._

```zig
error.BadKeywordName
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L25)

#### `checksum.VerifyError.BadValueSyntax`

_Error member._

```zig
error.BadValueSyntax
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L26)

#### `checksum.VerifyError.UnterminatedString`

_Error member._

```zig
error.UnterminatedString
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L27)

#### `checksum.VerifyError.MissingEnd`

_Error member._

```zig
error.MissingEnd
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L28)

#### `checksum.VerifyError.BadContinue`

_Error member._

```zig
error.BadContinue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L29)

#### `checksum.VerifyError.CardOverflow`

_Error member._

```zig
error.CardOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L30)

### `checksum.UpdateError`

Error set produced by `update`: device I/O, card formatting, the staging allocation, and a
missing placeholder keyword.

```zig
pub const UpdateError = errors.IoError || errors.HeaderError || errors.StructError ||
    Allocator.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L64)

#### `checksum.UpdateError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `checksum.UpdateError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `checksum.UpdateError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `checksum.UpdateError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `checksum.UpdateError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `checksum.UpdateError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `checksum.UpdateError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `checksum.UpdateError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `checksum.UpdateError.NonAsciiInHeader`

_Error member._

```zig
error.NonAsciiInHeader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L24)

#### `checksum.UpdateError.BadKeywordName`

_Error member._

```zig
error.BadKeywordName
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L25)

#### `checksum.UpdateError.BadValueSyntax`

_Error member._

```zig
error.BadValueSyntax
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L26)

#### `checksum.UpdateError.UnterminatedString`

_Error member._

```zig
error.UnterminatedString
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L27)

#### `checksum.UpdateError.MissingEnd`

_Error member._

```zig
error.MissingEnd
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L28)

#### `checksum.UpdateError.BadContinue`

_Error member._

```zig
error.BadContinue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L29)

#### `checksum.UpdateError.CardOverflow`

_Error member._

```zig
error.CardOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L30)

#### `checksum.UpdateError.MissingRequiredKeyword`

_Error member._

```zig
error.MissingRequiredKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L53)

#### `checksum.UpdateError.KeywordOrder`

_Error member._

```zig
error.KeywordOrder
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L54)

#### `checksum.UpdateError.BadBitpix`

_Error member._

```zig
error.BadBitpix
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L55)

#### `checksum.UpdateError.BadNaxis`

_Error member._

```zig
error.BadNaxis
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L56)

#### `checksum.UpdateError.BadDimensions`

_Error member._

```zig
error.BadDimensions
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L57)

#### `checksum.UpdateError.WrongHduType`

_Error member._

```zig
error.WrongHduType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L58)

#### `checksum.UpdateError.BadExtension`

_Error member._

```zig
error.BadExtension
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L59)

### `checksum.sumBytes`

Accumulate the FITS 1's-complement checksum of `bytes` into the running sum `prev`, returning
the new folded 32-bit value (CFITSIO `ff_csum` form).

`bytes` is walked in 4-byte **big-endian** groups (read through `endian.read`): each group's
high 16 bits are added to a high accumulator and its low 16 bits to a low accumulator, then
the carries are folded until both halves fit in 16 bits. A trailing run of fewer than four
bytes (only possible at a non-block-aligned end) is zero-padded on the right before summing.
Pass `0` for `prev` to start a fresh sum, or a previous result to continue one (the sum of a
concatenation equals continuing the accumulation, since FITS units are 4-byte aligned).

```zig
pub fn sumBytes(prev: u32, bytes: []const u8) u32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L76)

### `checksum.encodeChecksum`

Encode the 32-bit checksum `value` into the 16 ASCII bytes of a `CHECKSUM` value field, using
the Seaman–Pence algorithm (FITS 4.0 Appendix J).

Each of the four value bytes is spread over four characters whose sum equals the byte plus a
constant; ASCII punctuation between the digit/upper/lower ranges is avoided by an
incrementing fix-up that preserves that per-byte sum, and the result is rotated one position
to the right. `decodeChecksum` is the exact inverse. Callers that need the complement form
(so the HDU sums to all-ones) pass the complemented value here.

```zig
pub fn encodeChecksum(value: u32, out: *[16]u8) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L115)

### `checksum.decodeChecksum`

Decode a 16-character `CHECKSUM` value field back to its 32-bit checksum value — the exact
inverse of `encodeChecksum`.

The rotation is undone, then for each of the four byte positions the four contributing
characters are summed (their sum is the byte plus the encoder's constant `0xC0`) and the
constant removed, reconstructing the big-endian value.

```zig
pub fn decodeChecksum(card16: *const [16]u8) u32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L165)

### `checksum.datasum`

Compute `DATASUM`: the 1's-complement checksum over the **padded** data unit of `hdu`
(`ceil(data_bytes / 2880) * 2880` bytes from `hdu.data_off`). The trailing block fill is
summed as written on disk (zero for images/binary tables, ASCII space for ASCII tables).
The unit is read in block-aligned chunks via `fits.dev`, so memory stays bounded (§16).

```zig
pub fn datasum(fits: *Fits, hdu: *Hdu) errors.IoError!u32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L187)

### `checksum.update`

Recompute and write `DATASUM` then `CHECKSUM` for `hdu`, in that order (FR-SUM-1), and
rewrite the header to disk.

The header **must already contain placeholder `DATASUM` and `CHECKSUM` cards** (e.g.
`DATASUM = '0'`, `CHECKSUM = '0000000000000000'`); their values are replaced **in place** so
the card count — and therefore the data-unit offset — never changes. `DATASUM` is set first
(the `CHECKSUM` covers its card text); the `CHECKSUM` value is the Seaman–Pence encoding of
the complement of the whole-HDU sum, so the complete HDU then sums to all-ones. The padded data
unit is read exactly once; its folded sum is reused when the whole-HDU sum is formed. Returns
`error.MissingRequiredKeyword` if either placeholder card is absent.

```zig
pub fn update(fits: *Fits, hdu: *Hdu) UpdateError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L253)

### `checksum.ensureCards`

Reserve the `DATASUM`/`CHECKSUM` placeholder cards on `header` (idempotent). `checksum_on_close`
calls this at HDU-build time — before the header size, and thus the data offset, is fixed — so
the flush-time `update` only ever rewrites the two cards *in place* (a card is a fixed 80 bytes)
and never has to grow the header or shift the HDUs that follow.

```zig
pub fn ensureCards(header: *Header, alloc: Allocator) (errors.HeaderError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L285)

### `checksum.updateAll`

The body of `Fits.checksum_hook`: invoked by `flush` when `checksum_on_close` is set (FR-SUM-3).
Recompute the integrity cards of every HDU that carries them — the HDUs `appendHdu` reserved via
`ensureCards`. An HDU lacking the cards (e.g. one read from an existing file rather than
appended) is skipped rather than forcing a header reflow on flush. The return type is the wider
`FitsError` (not `update`'s `UpdateError`) so `&updateAll` matches the hook's
`*const fn (*Fits) FitsError!void` pointer type exactly.

```zig
pub fn updateAll(fits: *Fits) FitsError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L298)

### `checksum.verify`

Verify `hdu`'s integrity keywords (FR-SUM-2), reporting `match`/`mismatch`/`not_present` for
each.

`DATASUM` (if present) is read as a decimal string and compared with a fresh data-unit sum.
`CHECKSUM` (if present) is verified by combining that same data sum with the in-memory header:
a correctly-written `CHECKSUM` makes the complete HDU sum to all-ones, so any other value is a
mismatch. A `DATASUM` value that does not parse as a number is reported as `mismatch`.

```zig
pub fn verify(fits: *Fits, hdu: *Hdu) VerifyError!Report
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/checksum.zig#L316)

## `fingerprint`

Binding-facing, ephemeral BLAKE3-128 data fingerprints.

```zig
pub const fingerprint = @import("fingerprint.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L117)

### `fingerprint.Digest`

Canonical BLAKE3-128 digest bytes.

```zig
pub const Digest = [16]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fingerprint.zig#L5)

### `fingerprint.Hasher`

Incremental BLAKE3-128 hasher.

```zig
pub const Hasher = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fingerprint.zig#L8)

#### `fingerprint.Hasher.inner`

_No API documentation comment._

```zig
inner: std.crypto.hash.Blake3
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fingerprint.zig#L9)

#### `fingerprint.Hasher.init`

Initialize an empty fingerprint state.

```zig
pub fn init() Hasher
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fingerprint.zig#L12)

#### `fingerprint.Hasher.update`

Add bytes to the fingerprint state.

```zig
pub fn update(self: *Hasher, bytes: []const u8) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fingerprint.zig#L17)

#### `fingerprint.Hasher.final`

Return the digest without consuming the state.

```zig
pub fn final(self: *const Hasher) Digest
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fingerprint.zig#L22)

### `fingerprint.hash`

Hash one byte slice in a single call.

```zig
pub fn hash(bytes: []const u8) Digest
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/fingerprint.zig#L30)

## `TiledImage`

Tiled-compressed-image read view (FR-CMP-1/2).

```zig
pub const TiledImage = tiled_mod.TiledImage
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L122)

Resolved declaration:

```zig
pub const TiledImage = struct { ... };
```

### `TiledImage.base`

The underlying binary-table view (owns the column descriptors).

```zig
base: BinTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L405)

### `TiledImage.fits`

The owning file handle.

```zig
fits: *Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L407)

### `TiledImage.hdu`

The compressed-image HDU.

```zig
hdu: *Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L409)

### `TiledImage.ztype`

`ZCMPTYPE` codec.

```zig
ztype: Codec
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L411)

### `TiledImage.zbitpix`

`ZBITPIX`: BITPIX of the *uncompressed* image (8/16/32/64/-32/-64).

```zig
zbitpix: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L413)

### `TiledImage.znaxis`

`ZNAXIS`: dimensionality of the uncompressed image.

```zig
znaxis: u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L415)

### `TiledImage.znaxisn`

`ZNAXISn`: the uncompressed image dimensions (most-rapidly-varying first; owned).

```zig
znaxisn: []u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L417)

### `TiledImage.ztilen`

`ZTILEn`: the tile size along each axis (defaults `ZTILE1=ZNAXIS1`, rest `1`; owned).

```zig
ztilen: []u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L419)

### `TiledImage.npix`

Total pixel count (product of `ZNAXISn`).

```zig
npix: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L421)

### `TiledImage.ntiles_total`

Total tile count (product of `ceil(ZNAXISn/ZTILEn)`).

```zig
ntiles_total: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L423)

### `TiledImage.quantize`

`ZQUANTIZ` dither method.

```zig
quantize: Quantize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L425)

### `TiledImage.zdither0`

`ZDITHER0` seed, or `null`.

```zig
zdither0: ?i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L427)

### `TiledImage.params`

`ZNAMEn`/`ZVALn` codec parameters (owned).

```zig
params: []Param
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L429)

### `TiledImage.comp_col`

Column index of `COMPRESSED_DATA`, or `null`.

```zig
comp_col: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L431)

### `TiledImage.gzip_col`

Column index of `GZIP_COMPRESSED_DATA`, or `null`.

```zig
gzip_col: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L433)

### `TiledImage.uncomp_col`

Column index of `UNCOMPRESSED_DATA`, or `null`.

```zig
uncomp_col: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L435)

### `TiledImage.zscale_col`

Column index of a per-tile `ZSCALE`, or `null`.

```zig
zscale_col: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L437)

### `TiledImage.zzero_col`

Column index of a per-tile `ZZERO`, or `null`.

```zig
zzero_col: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L439)

### `TiledImage.zblank_col`

Column index of a per-tile `ZBLANK`, or `null`.

```zig
zblank_col: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L441)

### `TiledImage.zscale_kw`

`ZSCALE` keyword (used when there is no per-tile `ZSCALE` column), or `null`.

```zig
zscale_kw: ?f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L443)

### `TiledImage.zzero_kw`

`ZZERO` keyword (used when there is no per-tile `ZZERO` column), or `null`.

```zig
zzero_kw: ?f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L445)

### `TiledImage.zblank_kw`

`ZBLANK` keyword (used when there is no per-tile `ZBLANK` column), or `null`.

```zig
zblank_kw: ?i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L447)

### `TiledImage.of`

Build a tiled-image view over `hdu`. Requires `ZIMAGE = T` (else `error.WrongHduType`)
and a `BINTABLE` (validated by `BinTable.of`). Parses every mandatory `Z*` keyword
(`ZCMPTYPE`, `ZBITPIX`, `ZNAXIS`, `ZNAXISn`) — a missing one is `error.BadTiling`, an
invalid `ZBITPIX` is `error.BadBitpix` — applies the `ZTILEn` defaults, records
`ZQUANTIZ`/`ZDITHER0` and the `ZNAMEn`/`ZVALn` pairs, and resolves the payload columns.
The pixel product is validated against `Limits.max_naxis_product` before any later
allocation. Takes a borrow of `fits`/`hdu`; releases its own owned state in `deinit`.

```zig
pub fn of(fits: *Fits, hdu: *Hdu) OfError!TiledImage
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L456)

### `TiledImage.deinit`

Release all owned state (columns, dimension arrays, codec parameters).

```zig
pub fn deinit(self: *TiledImage, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L580)

### `TiledImage.dims`

The uncompressed image dimensions (`ZNAXISn`, most-rapidly-varying first).

```zig
pub fn dims(self: *const TiledImage) []const u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L588)

### `TiledImage.elementCount`

The number of elements in the uncompressed image (product of `ZNAXISn`).

```zig
pub fn elementCount(self: *const TiledImage) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L593)

### `TiledImage.tileCount`

The number of tiles covering the image (product of `ceil(ZNAXISn/ZTILEn)`); also the
number of table rows.

```zig
pub fn tileCount(self: *const TiledImage) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L599)

### `TiledImage.readAll`

Decode every covering tile and place its pixels into `out` (row-major, first axis
fastest), converting each stored value to `T` under the bulk policy and applying the
per-tile `ZSCALE`/`ZZERO` (`physical = ZZERO + ZSCALE × stored`) when present.

`out.len` must equal `elementCount()` (else `error.BadDimensions`). An unimplemented
`ZCMPTYPE` is `error.UnsupportedCodec`; a tile that decodes to the wrong byte length is
`error.CorruptTile`. Per-tile data is taken from `COMPRESSED_DATA`, falling back to
`GZIP_COMPRESSED_DATA` then `UNCOMPRESSED_DATA` when a tile's `COMPRESSED_DATA` cell is
empty; a tile with no payload at all reads as zeros.

```zig
pub fn readAll(self: *TiledImage, comptime T: type, out: []T) ReadError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L612)

## `writeCompressed`

Build a tiled-compressed image HDU (FR-CMP-4): GZIP write incl. float dithering.

```zig
pub const writeCompressed = tiled_mod.writeCompressed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L124)

Resolved declaration:

```zig
pub fn writeCompressed(comptime T: type, fits: *Fits, spec: CompressSpec, pixels: []const T) WriteCompressError!*Hdu
```

## `CompressSpec`

Specification for `writeCompressed` (codec/tiling/quantization).

```zig
pub const CompressSpec = tiled_mod.CompressSpec
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L126)

Resolved declaration:

```zig
pub const CompressSpec = struct { ... };
```

### `CompressSpec.bitpix`

BITPIX of the uncompressed image (`8/16/32/64/-32/-64`); stored as `ZBITPIX`.

```zig
bitpix: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1161)

### `CompressSpec.axes`

`ZNAXISn` (most-rapidly-varying first); must be non-empty with non-zero extents.

```zig
axes: []const u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1163)

### `CompressSpec.tile`

`ZTILEn`. `null` selects the default tiling: row strips (full first axis, 1 elsewhere),
except HCOMPRESS_1, which uses CFITSIO's 2-D row-block rule (see `writeCompressed`).
Deliberate divergence for EXPLICIT tiles: CFITSIO's author additionally rejects
HCOMPRESS tiles/images with a dimension under 4 pixels (`imcomp_init_table`); zigfitsio
accepts them (they encode/decode correctly here and in CFITSIO/funpack — the *decoders*
take any dims), but be aware such files sit outside CFITSIO's authoring envelope, and
Astropy refuses HCOMPRESS tiles that squeeze to one dimension (e.g. `{N, 1}`).

```zig
tile: ?[]const u64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1171)

### `CompressSpec.codec`

`ZCMPTYPE`. The write path implements `GZIP_1`/`GZIP_2` (any BITPIX), `RICE_1`/`PLIO_1`/
`HCOMPRESS_1` for integer 8/16/32-bit images, and `RICE_1`/`HCOMPRESS_1` additionally for
QUANTIZED float images (`quantize` set to a quantizing method; HCOMPRESS requires
`ZNAXIS ≥ 2` either way). Fail-loud rejections: PLIO + floats (`UnsupportedCodec` — its
0..2²⁴ range cannot hold quantized output), float + integer codec without quantization
(`UnsupportedCodec` — CFITSIO would silently truncate floats to ints), HCOMPRESS +
`subtractive_dither_2` (`DataConstraintViolated` — CFITSIO silently coerces to DITHER_1),
other invalid codec/BITPIX pairings (`DataConstraintViolated`), and `.unknown`
(`UnsupportedCodec`).

```zig
codec: Codec = .gzip_1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1181)

### `CompressSpec.quantize`

`ZQUANTIZ`. For a float `bitpix`, `no_dither`/`subtractive_dither_1`/`_2` quantizes
pixels to 32-bit integers with a per-tile linear map (FITS 4.0 §10.2) — the subtractive
kinds add the dither offset — storing per-tile `ZSCALE`/`ZZERO` columns; the quantized
integers then feed the codec (GZIP, RICE, or HCOMPRESS). `.none` stores float pixels
losslessly (GZIP only). Ignored for integer images.

```zig
quantize: Quantize = .none
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1187)

### `CompressSpec.zdither0`

`ZDITHER0` seed (used only when dithering).

```zig
zdither0: i64 = 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1189)

### `CompressSpec.quantize_level`

CFITSIO quantization level (`fits_set_quantize_level` / `fpack -q`), used when
`quantize` is a quantizing method: `> 0` sets the per-tile step to `sigma/level` (sigma
= the tile's MAD background noise, `compress/quantize.zig`), `0` means the CFITSIO
default (`sigma/4`), `< 0` is the absolute step `|level|`. `null` selects the default
with one backward-compatibility exception: the pre-existing dithered-GZIP combination
keeps zigfitsio's legacy fixed `(max−min)/100000` per-tile scheme (bytes unchanged for
existing callers) — set `quantize_level` explicitly (e.g. `4.0`) for CFITSIO-parity
quantization there. Non-finite values, or setting this without a quantizing `quantize`
method, are `error.DataConstraintViolated` (never silently ignored).

```zig
quantize_level: ?f32 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1199)

### `CompressSpec.hcomp_scale`

HCOMPRESS_1 lossy scale request (CFITSIO `fits_set_hcomp_scale` semantics): `0` (the
default) is lossless; `> 0` is noise-adaptive — each tile's integer scale becomes
`round(request × sigma)` where sigma is the tile's background noise
(`min(noise2, noise3, noise5)` MAD estimates, `imgstats.zig`); `< 0` uses `|request|`
directly as every tile's absolute scale (deterministic, data-independent). The request
is recorded as a float in `ZVAL1` (`ZNAME1 = 'SCALE'`), CFITSIO-identical. Non-finite
values — or setting this on a non-HCOMPRESS codec — are `error.DataConstraintViolated`
(never silently ignored).

```zig
hcomp_scale: f32 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1208)

### `CompressSpec.hcomp_smooth`

HCOMPRESS_1 decode-side smoothing request, recorded as `ZNAME2 = 'SMOOTH'`/`ZVAL2`
(CFITSIO `fits_set_hcomp_smooth`): conforming readers (zigfitsio, CFITSIO/funpack,
Astropy) apply `hsmooth` when decompressing lossy tiles. It does not change the
compressed bytes themselves and is a no-op for lossless (`hcomp_scale = 0`) files.
Setting it on a non-HCOMPRESS codec is `error.DataConstraintViolated`.

```zig
hcomp_smooth: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1214)

## `TileTable`

Tile-compressed-table (`ZTABLE=T`) read view (FR-CMP-5).

```zig
pub const TileTable = tiled_mod.TileTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L128)

Resolved declaration:

```zig
pub const TileTable = struct { ... };
```

### `TileTable.base`

_No API documentation comment._

```zig
base: BinTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1835)

### `TileTable.fits`

_No API documentation comment._

```zig
fits: *Fits
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1836)

### `TileTable.hdu`

_No API documentation comment._

```zig
hdu: *Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1837)

### `TileTable.orig_rows`

`ZNAXIS2`: original (uncompressed) row count.

```zig
orig_rows: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1839)

### `TileTable.tilelen`

`ZTILELEN`: rows per tile (defaults to `orig_rows`, i.e. a single tile).

```zig
tilelen: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1841)

### `TileTable.ntiles`

Number of tiles (`= NAXIS2`).

```zig
ntiles: u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1843)

### `TileTable.cols`

Per original-column metadata (owned).

```zig
cols: []TableColInfo
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1845)

### `TileTable.ofTable`

Parse a tile-compressed table over `hdu`. Requires `ZTABLE = T` (else `error.WrongHduType`)
and the original-column descriptors `ZFORMn` (`error.BadTiling` if missing). `ZCTYPn`
defaults to `GZIP_1`.

```zig
pub fn ofTable(fits: *Fits, hdu: *Hdu) OfError!TileTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1850)

### `TileTable.deinit`

Release owned state.

```zig
pub fn deinit(self: *TileTable, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1904)

### `TileTable.readColumn`

Decompress column `col_index` of every tile into `out` (length `ZNAXIS2 × repeat`,
row-major). Only `GZIP_1`/`GZIP_2` columns are decoded (CMP-9); another `ZCTYPn` is
`error.UnsupportedCodec`. An empty tile cell reads as zeros.

```zig
pub fn readColumn(self: *TileTable, comptime T: type, col_index: u16, out: []T) ReadError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/tiled.zig#L1912)

## `rice`

RICE_1 integer tile codec (FR-CMP-3, §10.4.1).

```zig
pub const rice = @import("compress/rice.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L130)

### `rice.RiceError`

Errors surfaced by the RICE_1 codec. `DataConstraintViolated` flags an unsupported/misaligned
request (caller bug); `CorruptTile` flags a malformed compressed stream; `OutOfMemory` comes
from the allocator.

```zig
pub const RiceError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/rice.zig#L48)

#### `rice.RiceError.DataConstraintViolated`

_Error member._

```zig
error.DataConstraintViolated
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/rice.zig#L48)

#### `rice.RiceError.CorruptTile`

_Error member._

```zig
error.CorruptTile
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/rice.zig#L48)

#### `rice.RiceError.OutOfMemory`

_Error member._

```zig
error.OutOfMemory
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/rice.zig#L48)

### `rice.decompress`

Decode a RICE_1 tile of `nelem` elements of `bytepix` (∈ {1,2,4}) bytes each, coded with the
given `blocksize`. Returns `nelem * bytepix` native-endian element bytes (caller owns).
`bytepix` not in {1,2,4} or `blocksize == 0` is `error.DataConstraintViolated`; a truncated or
malformed stream is `error.CorruptTile`.

```zig
pub fn decompress(alloc: Allocator, src: []const u8, nelem: usize, bytepix: u8, blocksize: u32) RiceError![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/rice.zig#L54)

### `rice.compress`

Encode `data` (= `nelem * bytepix` native-endian element bytes) as a RICE_1 stream with the
given `blocksize`. Returns the compressed bytes (caller owns). `bytepix` not in {1,2,4},
`blocksize == 0`, or a `data.len` not a multiple of `bytepix` is `error.DataConstraintViolated`.

```zig
pub fn compress(alloc: Allocator, data: []const u8, bytepix: u8, blocksize: u32) RiceError![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/rice.zig#L67)

## `plio`

PLIO_1 run-length mask codec (FR-CMP-3, §10.4.3).

```zig
pub const plio = @import("compress/plio.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L132)

### `plio.PlioError`

Codec error set shared with `tiled.zig` (the integrator plugs `decompress`/`compress` in
behind the `PLIO_1` `ZCMPTYPE`). Kept identical to the rice/hcompress sibling codecs.

```zig
pub const PlioError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/plio.zig#L61)

#### `plio.PlioError.DataConstraintViolated`

_Error member._

```zig
error.DataConstraintViolated
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/plio.zig#L61)

#### `plio.PlioError.CorruptTile`

_Error member._

```zig
error.CorruptTile
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/plio.zig#L61)

#### `plio.PlioError.OutOfMemory`

_Error member._

```zig
error.OutOfMemory
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/plio.zig#L61)

### `plio.mask_max`

Largest mask value PLIO can carry: 24 bits.

```zig
pub const mask_max: i64 = (1 << 24) - 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/plio.zig#L64)

### `plio.decompress`

Decompress a PLIO_1 line list (`src`, big-endian 16-bit words) into exactly `nelem` mask
values in `0..2^24-1`. Caller owns the returned slice. `nelem == 0` with empty `src` yields
an empty (still owned) slice.

```zig
pub fn decompress(alloc: Allocator, src: []const u8, nelem: usize) PlioError![]i32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/plio.zig#L88)

### `plio.compress`

Compress a 1-D mask line `data` (non-negative values in `0..2^24-1`) into a PLIO_1 line list
(big-endian 16-bit words). Caller owns the returned slice. Empty input yields an empty (owned)
slice. The encoder picks economically between ZN/HN/PN to lay down runs and SH/IH/DH/IS/DS to
move the high value, reusing the high register across runs so repeated labels stay cheap.

```zig
pub fn compress(alloc: Allocator, data: []const i32) PlioError![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/plio.zig#L179)

## `hcompress`

HCOMPRESS_1 codec (FR-CMP-3, §10.4.4).

```zig
pub const hcompress = @import("compress/hcompress.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L134)

### `hcompress.HcompressError`

Errors from `compress`/`decompress`. `DataConstraintViolated` is a caller/shape error (e.g.
a non-2-D request); `CorruptTile` is a malformed/truncated/out-of-range compressed stream.

```zig
pub const HcompressError = error { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L58)

#### `hcompress.HcompressError.DataConstraintViolated`

_Error member._

```zig
error.DataConstraintViolated
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L58)

#### `hcompress.HcompressError.CorruptTile`

_Error member._

```zig
error.CorruptTile
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L58)

#### `hcompress.HcompressError.OutOfMemory`

_Error member._

```zig
error.OutOfMemory
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L58)

### `hcompress.Decoded`

A decoded tile: the recovered `nx*ny` pixels (caller owns `data`) plus the geometry read
back from the stream header.

```zig
pub const Decoded = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L80)

#### `hcompress.Decoded.data`

Recovered pixels, row-major with the first axis (`nx` rows) varying slowest.

```zig
data: []i32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L82)

#### `hcompress.Decoded.nx`

Number of rows (first/slow axis).

```zig
nx: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L84)

#### `hcompress.Decoded.ny`

Number of columns (second/fast axis).

```zig
ny: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L86)

### `hcompress.compress`

Compress an `nx × ny` 2-D `i32` tile (row-major, `data[r*ny + c]`) with HCOMPRESS_1.

`scale` controls quantization: `0` (or `1`) is lossless; `scale > 1` divides coefficients
(lossy). `data.len` must equal `nx*ny` and both axes must be non-zero, else
`error.DataConstraintViolated` (HCOMPRESS is 2-D only). Caller owns the returned stream.

```zig
pub fn compress(alloc: Allocator, data: []const i32, nx: usize, ny: usize, scale: i32) HcompressError![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L96)

### `hcompress.DecodeOpts`

Decode-side options for `decompress`.

```zig
pub const DecodeOpts = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L207)

#### `hcompress.DecodeOpts.smooth`

Apply CFITSIO `hsmooth` coefficient smoothing during the inverse transform. This is the
file-level `ZNAME2 = 'SMOOTH'` / `ZVAL2` request (FITS 4.0 Table 39) — it is NOT part of
the compressed stream itself. A no-op when the stream's embedded `scale <= 1` (lossless),
exactly as in CFITSIO.

```zig
smooth: bool = false
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L212)

### `hcompress.decompress`

Decompress an HCOMPRESS_1 stream produced by `compress` (or any standard-layout encoder).
Reads `nx`, `ny`, `scale`, `sumall` and the per-quadrant plane counts, inverts the quadtree
coder, the quantization and the H-transform (smoothing per `opts`), and returns the recovered
pixels. A bad magic, truncated body, or out-of-range value is `error.CorruptTile`. Caller owns
`Decoded.data`.

```zig
pub fn decompress(alloc: Allocator, src: []const u8, nelem: usize, opts: DecodeOpts) HcompressError!Decoded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/hcompress.zig#L220)

## `gzip`

GZIP_1/GZIP_2 tile codecs (FR-CMP-2, §10.4.2).

```zig
pub const gzip = @import("compress/gzip.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L136)

### `gzip.gzipEncode`

GZIP_1: compress raw `in` bytes into a gzip stream. Caller owns the returned slice.

```zig
pub fn gzipEncode(alloc: Allocator, in: []const u8) (CompressError || Alloc)![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/gzip.zig#L17)

### `gzip.gzipDecode`

GZIP_1: decompress a gzip stream into raw bytes, bounded by `max_out` (NFR-SAFE-1).
Caller owns the returned slice.

```zig
pub fn gzipDecode(alloc: Allocator, in: []const u8, max_out: u64) (CompressError || Alloc)![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/gzip.zig#L38)

### `gzip.appendBounded`

Append through EOF with an inclusive payload ceiling. Capacity growth never exceeds it.

```zig
pub fn appendBounded(alloc: Allocator, reader: *std.Io.Reader, out: *std.ArrayList(u8), max_out: u64) (Alloc || error{ LimitExceeded, ReadFailed })!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/gzip.zig#L48)

### `gzip.decodeMembers`

Decode every RFC-1952 member and verify each footer against that member's payload.
The aggregate payload ceiling is inclusive; the caller supplies reusable deflate scratch.

```zig
pub fn decodeMembers(alloc: Allocator, reader: *std.Io.Reader, window: []u8, max_out: u64) (Alloc || error{ LimitExceeded, Corrupt })![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/gzip.zig#L72)

### `gzip.gzip2Decode`

GZIP_2: decompress, then un-shuffle for the given element byte width. `elem_width` of 1
(B/A/L) means no shuffle was applied, so this is identical to `gzipDecode`. Caller owns
the returned slice.

```zig
pub fn gzip2Decode(alloc: Allocator, in: []const u8, elem_width: usize, max_out: u64) (CompressError || Alloc)![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/gzip.zig#L95)

### `gzip.gzip2Encode`

GZIP_2: shuffle for the given element byte width, then compress. `elem_width` of 1 means
no shuffle. Caller owns the returned slice.

```zig
pub fn gzip2Encode(alloc: Allocator, in: []const u8, elem_width: usize) (CompressError || Alloc)![]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/gzip.zig#L111)

## `dither`

Subtractive dithering + the FITS random generator (FR-CMP-4, §10.2).

```zig
pub const dither = @import("compress/dither.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L138)

### `dither.random_count`

Number of entries in the global random-number table (FITS 4.0 Appendix I).

```zig
pub const random_count: usize = 10_000
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L31)

### `dither.null_value`

Reserved integer that represents an undefined / NaN floating-point pixel (`= −(2^31−1)`,
FITS 4.0 §10.2.1). Excluded from the dither math; reads back as NaN.

```zig
pub const null_value: i32 = -2147483647
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L35)

### `dither.zero_value`

Reserved integer that `SUBTRACTIVE_DITHER_2` uses to represent an exact `0.0` pixel
(`= −(2^31−2)`, FITS 4.0 §10.2.1). Reads back as exactly `0.0`.

```zig
pub const zero_value: i32 = -2147483646
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L39)

### `dither.reserved_count`

How many integers at the bottom of the `i32` range are reserved (starting at `null_value`)
and therefore never produced for an ordinary pixel (FITS 4.0 §10.2.1). Includes both
`null_value` and `zero_value`.

```zig
pub const reserved_count: i32 = 10
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L44)

### `dither.DitherKind`

The floating-point dither method named by `ZQUANTIZ` (FITS 4.0 §10.2).

```zig
pub const DitherKind = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L53)

#### `dither.DitherKind.none`

`NO_DITHER` (or absent): quantize by plain rounding, no random perturbation.

```zig
none
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L55)

#### `dither.DitherKind.subtractive_1`

`SUBTRACTIVE_DITHER_1`: add `r − 0.5` before rounding and undo on read.

```zig
subtractive_1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L57)

#### `dither.DitherKind.subtractive_2`

`SUBTRACTIVE_DITHER_2`: as `subtractive_1`, but exact `0.0` pixels are preserved
losslessly via `zero_value` (§10.2.1).

```zig
subtractive_2
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L60)

#### `dither.DitherKind.fromName`

Map a `ZQUANTIZ` string (case-insensitive, blank-trimmed) to a `DitherKind`. Returns
`null` for an unrecognized value so the caller can report it precisely rather than
silently treating it as `none`.

```zig
pub fn fromName(s_in: []const u8) ?DitherKind
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L65)

### `dither.fitsRandom`

Build the global 10000-entry random table (Appendix I): starting from seed `1`, draw 10000
Park–Miller values and store `seed / pm_m` (a number in `[0,1)`) for each. The drawn seeds
match the canonical sequence whose 10000th value is `1043618065`. Caller owns the slice.

```zig
pub fn fitsRandom(alloc: Allocator) Allocator.Error![]f32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L88)

### `dither.quantize`

Quantize one floating-point `value` to its stored integer under the per-tile linear map and a
single dither draw `r = dither_value ∈ [0,1)` (FITS 4.0 §10.2):

  `stored = round((value − zzero) / zscale + r − 0.5)`.

A NaN `value` maps to `null_value` (§10.2.1). Results are saturated to the `i32` range and
nudged out of the reserved low band so an ordinary pixel never collides with a sentinel.
This is the *plain* helper; exact-zero preservation (`SUBTRACTIVE_DITHER_2`) is layered on by
`Dither.quantizeNext`.

```zig
pub fn quantize(value: f32, zscale: f64, zzero: f64, dither_value: f32) i32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L115)

### `dither.unquantize`

Reconstruct the floating-point value from its `stored` integer, the per-tile linear map, and
the matching dither draw `r = dither_value` (FITS 4.0 §10.2):

  `value = (stored − r + 0.5) × zscale + zzero`.

`null_value` reads back as NaN (§10.2.1). This is the exact inverse of `quantize` to within
half a quantization step (`zscale/2`). Exact-zero handling for `SUBTRACTIVE_DITHER_2` is
layered on by `Dither.unquantizeNext`.

Computed and returned in f64 so a `ZBITPIX = -64` consumer keeps full double precision
(CFITSIO/astropy dequantize in double; funneling through f32 corrupts every pixel of a
quantized double image). `dither_value` stays f32 — CFITSIO's random table is float, and
bit-for-bit parity requires using the same f32 value.

`@mulAdd` (a true fused multiply-add on every target — Zig falls back to a correctly-rounded
software fma where hardware lacks one) mirrors what CFITSIO's and astropy's C builds do on
FMA hardware: clang/gcc default `-ffp-contract=on` fuses the `* scale + zero` of
`unquantize_i4r8`, so a plain mul-then-add here differs from funpack/astropy by 1 ULP on
~0.6 % of double pixels. The fused form is also the correctly-rounded (single-rounding)
result and is byte-deterministic across zigfitsio targets. That determinism costs decode
speed where no hardware fma exists (notably wasm32, which lowers this to a per-pixel
software fma) — accepted so every binding decodes the same file to the same bytes.

```zig
pub fn unquantize(stored: i32, zscale: f64, zzero: f64, dither_value: f32) f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L145)

### `dither.tileOffset`

The per-tile starting index into the random table: `(tile_index + ZDITHER0 - 1) mod
random_count`, where `tile_index` is the 0-based tile/row number. `@mod` keeps the result in
`[0, random_count)` even for a negative sum.

The `- 1` matches CFITSIO/fpack/astropy — the de-facto standard every real dithered file is
written and read against — which seeds the table at `(irow - 1 + ZDITHER0 - 1) % N_RANDOM`
with `irow` 1-based (i.e. `irow - 1 == tile_index`). The FITS 4.0 standard's *literal* Eq. text
omits this offset; following it (as this code originally did) mis-decodes every
SUBTRACTIVE_DITHER file exchanged with the ecosystem by one table entry.

```zig
pub fn tileOffset(zdither0: i64, tile_index: u64) usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L159)

### `dither.Dither`

A per-tile dithering cursor over the global random table (FITS 4.0 §10.2). Encode and decode
of the *same* tile must drive two `Dither`s initialized identically so they consume the same
dither sequence in lock-step.

The cursor mirrors the reference convention: the tile's outer index `iseed` is
`tileOffset(ZDITHER0, tile_index)`, and the first draw position within the table is
`floor(table[iseed] × 500)`. After every pixel the draw position advances by one; when it
reaches the end of the table it wraps and re-seeds from the next `iseed` entry. The draw
advances for *every* pixel — including NaN/zero specials — so both sides stay aligned.

```zig
pub const Dither = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L173)

#### `dither.Dither.table`

The global random table (borrowed; produced by `fitsRandom`).

```zig
table: []const f32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L175)

#### `dither.Dither.kind`

The dither method in effect for this tile.

```zig
kind: DitherKind
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L177)

#### `dither.Dither.iseed`

Outer index into `table`, used to re-seed `draw` when it wraps.

```zig
iseed: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L179)

#### `dither.Dither.draw`

Current draw position into `table` (the index of the next random value to use).

```zig
draw: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L181)

#### `dither.Dither.init`

Initialize the cursor for tile `tile_index` (0-based) given the header's `ZDITHER0`
(`zdither0`). `table` must have `random_count` entries.

```zig
pub fn init(table: []const f32, kind: DitherKind, zdither0: i64, tile_index: u64) Dither
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L185)

#### `dither.Dither.quantizeNext`

Quantize the next pixel, consuming one dither draw. Applies the §10.2.1 specials on top of
`quantize`: NaN → `null_value`; under `subtractive_2`, exact `0.0` → `zero_value`. Under
`none` the draw is still consumed but `r` is ignored (plain rounding).

```zig
pub fn quantizeNext(self: *Dither, value: f32, zscale: f64, zzero: f64) i32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L219)

#### `dither.Dither.unquantizeNext`

Reconstruct the next pixel, consuming one dither draw. Applies the §10.2.1 specials on top
of `unquantize`: `null_value` → `null_out` (pass NaN, or a `BLANK` substitute); under
`subtractive_2`, `zero_value` → exactly `0.0`.

```zig
pub fn unquantizeNext(self: *Dither, stored: i32, zscale: f64, zzero: f64, null_out: f64) f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/compress/dither.zig#L231)

## `Iterator`

High-level work-function iterator over columns/pixels (FR-ITR-*).

```zig
pub const Iterator = @import("iterator.zig").Iterator
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L142)

Resolved declaration:

```zig
pub fn Iterator(comptime Cols: type, comptime E: type) type
```

### `Iterator.Role`

How a bound column participates in each work call: read into the buffer before
(`in`), written back from the buffer after (`out`), or both (`inout`).

```zig
pub const Role = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L135)

#### `Iterator.Role.in`

_No API documentation comment._

```zig
in
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L135)

#### `Iterator.Role.out`

_No API documentation comment._

```zig
out
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L135)

#### `Iterator.Role.inout`

_No API documentation comment._

```zig
inout
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L135)

### `Iterator.Binding`

One field-to-column binding: which column (`ref`), its `role`, and the name of the
`Cols` field it fills (`field`). Provide one per field of `Cols`.

```zig
pub const Binding = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L139)

#### `Iterator.Binding.ref`

The table column, by 0-based index or (wildcard-capable) name.

```zig
ref: ColumnRef
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L141)

#### `Iterator.Binding.role`

Input / output / input-output participation.

```zig
role: Role
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L143)

#### `Iterator.Binding.field`

The `Cols` field name this binding drives (matched by `std.mem.eql`).

```zig
field: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L145)

#### `Iterator.Binding.null_sentinel`

Optional null substitution for this column, applied symmetrically on read
(stored null ⇒ sentinel) and write-back (sentinel ⇒ stored null). The variant
should match the column's element kind; `.none` ⇒ raw nulls (the default).

```zig
null_sentinel: NullSentinel = .none
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L149)

### `Iterator.bindings`

The bindings, one per field of `Cols` (order-independent; matched by `field`).

```zig
bindings: []const Binding
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L153)

### `Iterator.RunError`

The error set produced by `run`: every library error plus the caller's `E`.

```zig
pub const RunError = errors.Error || E
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L156)

#### `Iterator.RunError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `Iterator.RunError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `Iterator.RunError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `Iterator.RunError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `Iterator.RunError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `Iterator.RunError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `Iterator.RunError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `Iterator.RunError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `Iterator.RunError.NonAsciiInHeader`

_Error member._

```zig
error.NonAsciiInHeader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L24)

#### `Iterator.RunError.BadKeywordName`

_Error member._

```zig
error.BadKeywordName
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L25)

#### `Iterator.RunError.BadValueSyntax`

_Error member._

```zig
error.BadValueSyntax
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L26)

#### `Iterator.RunError.UnterminatedString`

_Error member._

```zig
error.UnterminatedString
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L27)

#### `Iterator.RunError.MissingEnd`

_Error member._

```zig
error.MissingEnd
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L28)

#### `Iterator.RunError.BadContinue`

_Error member._

```zig
error.BadContinue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L29)

#### `Iterator.RunError.CardOverflow`

_Error member._

```zig
error.CardOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L30)

#### `Iterator.RunError.StructuralKeyword`

_Error member._

```zig
error.StructuralKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L36)

#### `Iterator.RunError.InvalidHeaderOperation`

_Error member._

```zig
error.InvalidHeaderOperation
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L37)

#### `Iterator.RunError.TransactionConflict`

_Error member._

```zig
error.TransactionConflict
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L38)

#### `Iterator.RunError.BufferTooSmall`

_Error member._

```zig
error.BufferTooSmall
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L39)

#### `Iterator.RunError.WrongValueType`

_Error member._

```zig
error.WrongValueType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L46)

#### `Iterator.RunError.ValueUndefined`

_Error member._

```zig
error.ValueUndefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L47)

#### `Iterator.RunError.KeywordNotFound`

_Error member._

```zig
error.KeywordNotFound
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L48)

#### `Iterator.RunError.MissingRequiredKeyword`

_Error member._

```zig
error.MissingRequiredKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L53)

#### `Iterator.RunError.KeywordOrder`

_Error member._

```zig
error.KeywordOrder
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L54)

#### `Iterator.RunError.BadBitpix`

_Error member._

```zig
error.BadBitpix
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L55)

#### `Iterator.RunError.BadNaxis`

_Error member._

```zig
error.BadNaxis
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L56)

#### `Iterator.RunError.BadDimensions`

_Error member._

```zig
error.BadDimensions
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L57)

#### `Iterator.RunError.WrongHduType`

_Error member._

```zig
error.WrongHduType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L58)

#### `Iterator.RunError.BadExtension`

_Error member._

```zig
error.BadExtension
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L59)

#### `Iterator.RunError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `Iterator.RunError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `Iterator.RunError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `Iterator.RunError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `Iterator.RunError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `Iterator.RunError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `Iterator.RunError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `Iterator.RunError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `Iterator.RunError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `Iterator.RunError.Overflow`

_Error member._

```zig
error.Overflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L77)

#### `Iterator.RunError.PrecisionLoss`

_Error member._

```zig
error.PrecisionLoss
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L78)

#### `Iterator.RunError.NotRepresentable`

_Error member._

```zig
error.NotRepresentable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L79)

#### `Iterator.RunError.NanToInt`

_Error member._

```zig
error.NanToInt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L80)

#### `Iterator.RunError.ChecksumMismatch`

_Error member._

```zig
error.ChecksumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L85)

#### `Iterator.RunError.DatasumMismatch`

_Error member._

```zig
error.DatasumMismatch
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L86)

#### `Iterator.RunError.UnsupportedCodec`

_Error member._

```zig
error.UnsupportedCodec
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L92)

#### `Iterator.RunError.CorruptTile`

_Error member._

```zig
error.CorruptTile
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L93)

#### `Iterator.RunError.BadTiling`

_Error member._

```zig
error.BadTiling
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L94)

#### `Iterator.RunError.DataConstraintViolated`

_Error member._

```zig
error.DataConstraintViolated
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L95)

#### `Iterator.RunError.BadWcs`

_Error member._

```zig
error.BadWcs
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L100)

#### `Iterator.RunError.UnsupportedProjection`

_Error member._

```zig
error.UnsupportedProjection
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L101)

#### `Iterator.RunError.NonInvertible`

_Error member._

```zig
error.NonInvertible
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L102)

#### `Iterator.RunError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

#### `Iterator.RunError.OutOfMemory`

_Included through a compiler-reflected composed error set._

```zig
error.OutOfMemory
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L156)

### `Iterator.run`

Drive `work(n, *Cols)` over the table in chunks. For each chunk of up to `group`
rows (`group == 0` ⇒ a bounded, memory-budgeted default), the iterator reads every
`in`/`inout` column into its reused buffer, re-slices the `Cols` view to the chunk's
`n` rows, invokes `work`, then writes every `out`/`inout` column back. `n` is the
row count for the call (the last chunk may be short). A `work` error of type `E`
propagates with its concrete type; library failures surface as their narrow
`Error` members. Buffers are allocated once and reused — no per-element or per-chunk
allocation (NFR-PERF-1/3).

```zig
pub fn run(self: *Self, table: *BinTable, group: usize, work: *const fn (n: usize, cols: *Cols) E!void) RunError!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/iterator.zig#L166)

## `validate`

fitsverify-style conformance pass (FR-VAL-*).

```zig
pub const validate = @import("validate.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L146)

### `validate.Severity`

How serious a finding is (FR-VAL-2). `err` is a hard FITS 4.0 conformance violation;
`warning` is a recommendation or a non-mandatory irregularity.

```zig
pub const Severity = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L43)

#### `validate.Severity.err`

_No API documentation comment._

```zig
err
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L43)

#### `validate.Severity.warning`

_No API documentation comment._

```zig
warning
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L43)

### `validate.Finding`

One structural finding produced by `verify`.

`hdu` is the **1-based** HDU number the finding belongs to, or `0` for a whole-file finding
(e.g. block sizing). `kw` is the offending keyword name (allocator-owned when non-null) or
`null` when the finding is not keyword-specific. `msg` is a static string literal and is
never freed. Free a list of findings with `deinitFindings`.

```zig
pub const Finding = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L51)

#### `validate.Finding.severity`

Error vs warning classification.

```zig
severity: Severity
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L53)

#### `validate.Finding.hdu`

1-based HDU number, or 0 for a whole-file finding.

```zig
hdu: u32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L55)

#### `validate.Finding.kw`

Offending keyword name, allocator-owned (freed by `deinitFindings`), or `null`.

```zig
kw: ?[]const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L57)

#### `validate.Finding.msg`

Human-readable description; a static string literal (never freed).

```zig
msg: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L59)

### `validate.Findings`

The list type returned by `verify`. Caller-owned; release with `deinitFindings`.

```zig
pub const Findings = std.ArrayList(Finding)
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L63)

### `validate.VerifyError`

Error set produced by `verify`: a genuine device failure or an allocation failure. Every
*structural* problem is reported as a `Finding`, not returned as an error.

```zig
pub const VerifyError = errors.IoError || Allocator.Error
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L67)

#### `validate.VerifyError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `validate.VerifyError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `validate.VerifyError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `validate.VerifyError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `validate.VerifyError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `validate.VerifyError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `validate.VerifyError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `validate.VerifyError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

### `validate.verify`

Run the structural validation pass over `fits` (forcing a full HDU scan) and return the list
of all findings (FR-VAL-1/2). The caller owns the result and must release it with
`deinitFindings`. A valid file yields no `err` findings.

```zig
pub fn verify(alloc: Allocator, fits: *Fits) VerifyError!Findings
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L72)

### `validate.deinitFindings`

Release a `Findings` list returned by `verify`, freeing every owned `kw` string and the list
backing store. `msg` fields are static literals and are not freed.

```zig
pub fn deinitFindings(alloc: Allocator, findings: *Findings) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/validate.zig#L109)

## `Wcs`

The WCS keyword set parse/serialize (FR-WCS-1).

```zig
pub const Wcs = @import("wcs/keys.zig").Wcs
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L150)

Resolved declaration:

```zig
pub const Wcs = struct { ... };
```

### `Wcs.alt`

_No API documentation comment._

```zig
alt: u8 = ' '
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L34)

### `Wcs.axes`

_No API documentation comment._

```zig
axes: u16 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L35)

### `Wcs.ctype`

_No API documentation comment._

```zig
ctype: [][]u8 = &.{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L36)

### `Wcs.cunit`

_No API documentation comment._

```zig
cunit: [][]u8 = &.{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L37)

### `Wcs.crpix`

_No API documentation comment._

```zig
crpix: []f64 = &.{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L38)

### `Wcs.crval`

_No API documentation comment._

```zig
crval: []f64 = &.{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L39)

### `Wcs.cdelt`

_No API documentation comment._

```zig
cdelt: []f64 = &.{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L40)

### `Wcs.crota`

_No API documentation comment._

```zig
crota: []f64 = &.{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L41)

### `Wcs.transform`

_No API documentation comment._

```zig
transform: Transform = .none
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L42)

### `Wcs.pv`

_No API documentation comment._

```zig
pv: []PvTerm = &.{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L43)

### `Wcs.ps`

_No API documentation comment._

```zig
ps: []PsTerm = &.{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L44)

### `Wcs.lonpole`

_No API documentation comment._

```zig
lonpole: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L45)

### `Wcs.latpole`

_No API documentation comment._

```zig
latpole: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L46)

### `Wcs.equinox`

_No API documentation comment._

```zig
equinox: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L47)

### `Wcs.radesys`

_No API documentation comment._

```zig
radesys: ?[]u8 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L48)

### `Wcs.fromHeader`

Read the WCS keyword set for alternate `alt` (`' '` for the primary). `WCSAXES`
defaults to `NAXIS`. Returns `error.BadWcs` if both `CDi_j` and `PCi_j` are present.

```zig
pub fn fromHeader(a: Allocator, h: *const Header, alt: u8) (WcsError || std.mem.Allocator.Error)!Wcs
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L52)

### `Wcs.writeTo`

Replace this alternate WCS description, preserving other alternates and unrelated cards.
Legacy CROTA rotation is emitted as an equivalent sparse PC matrix.

```zig
pub fn writeTo(self: *const Wcs, a: Allocator, h: *Header) (WcsError || @import("../errors.zig").HeaderError || std.mem.Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L120)

### `Wcs.celestialAxes`

Find the unique matching longitude/latitude axes without validating a projection.

```zig
pub fn celestialAxes(self: *const Wcs) WcsError!struct { lon: usize, lat: usize }
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L192)

### `Wcs.legacyCd`

AIPS CROTA linear transform, absorbing CDELT on the two celestial axes.

```zig
pub fn legacyCd(self: *const Wcs, lon: usize, lat: usize) [2][2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L219)

### `Wcs.deinit`

Release all allocator-owned strings and matrices in this WCS definition.

```zig
pub fn deinit(self: *Wcs, a: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/keys.zig#L230)

## `Celestial`

Celestial pixel<->world transforms (FR-WCS-2).

```zig
pub const Celestial = @import("wcs/celestial.zig").Celestial
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L152)

Resolved declaration:

```zig
pub const Celestial = struct { ... };
```

### `Celestial.proj`

_No API documentation comment._

```zig
proj: Projection
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L67)

### `Celestial.lon_axis`

Zero-based index of the longitude axis in the source WCS.

```zig
lon_axis: usize = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L69)

### `Celestial.lat_axis`

Zero-based index of the latitude axis in the source WCS.

```zig
lat_axis: usize = 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L71)

### `Celestial.crpix`

_No API documentation comment._

```zig
crpix: [2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L72)

### `Celestial.crval`

_No API documentation comment._

```zig
crval: [2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L73)

### `Celestial.phi_p`

Native longitude of the celestial pole (`LONPOLE`, `φ_p`), radians.

```zig
phi_p: f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L75)

### `Celestial.alpha_p`

Celestial coordinates of the native pole `(α_p, δ_p)`, radians — the axis of the
native→celestial spherical rotation, derived from the projection's reference point.

```zig
alpha_p: f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L78)

### `Celestial.delta_p`

_No API documentation comment._

```zig
delta_p: f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L79)

### `Celestial.m`

The 2×2 linear transform (intermediate = M · (pixel − CRPIX)), absorbing CDELT.

```zig
m: [2][2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L81)

### `Celestial.minv`

Inverse of `m`.

```zig
minv: [2][2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L83)

### `Celestial.fromWcs`

Build a celestial transform from a parsed `Wcs`. Requires exactly one complementary
longitude/latitude pair whose `CTYPEi` values carry the same projection code.
A PC/CD term from an omitted pixel axis into either celestial row is not representable
by this two-pixel API and returns `error.BadWcs`.
`error.UnsupportedProjection` / `error.BadWcs` otherwise.

```zig
pub fn fromWcs(w: *const Wcs) WcsError!Celestial
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L90)

### `Celestial.pixelToWorld`

Convert a 1-based pixel coordinate `[longitude-axis pixel, latitude-axis pixel]` to
celestial `[lon_deg, lat_deg]`. The pair need not be FITS Axes 1 and 2.

```zig
pub fn pixelToWorld(self: *const Celestial, pix: [2]f64) WcsError![2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L150)

### `Celestial.worldToPixel`

Convert celestial `[lon_deg, lat_deg]` to a 1-based pixel coordinate ordered
`[longitude-axis pixel, latitude-axis pixel]`. The pair need not be FITS Axes 1 and 2.

```zig
pub fn worldToPixel(self: *const Celestial, world: [2]f64) WcsError![2]f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/celestial.zig#L164)

## `Spectral`

Spectral coordinate keywords (FR-WCS-3).

```zig
pub const Spectral = @import("wcs/spectral.zig").Spectral
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L154)

Resolved declaration:

```zig
pub const Spectral = struct { ... };
```

### `Spectral.axis`

_No API documentation comment._

```zig
axis: usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L81)

### `Spectral.type`

_No API documentation comment._

```zig
type: SpectralType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L82)

### `Spectral.ctype`

The full `CTYPEi` code (owned), e.g. `FREQ` or `VOPT-F2W`.

```zig
ctype: []u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L84)

### `Spectral.unit`

_No API documentation comment._

```zig
unit: ?[]u8 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L85)

### `Spectral.crpix`

_No API documentation comment._

```zig
crpix: f64 = 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L86)

### `Spectral.crval`

_No API documentation comment._

```zig
crval: f64 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L87)

### `Spectral.cdelt`

_No API documentation comment._

```zig
cdelt: f64 = 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L88)

### `Spectral.restfrq`

_No API documentation comment._

```zig
restfrq: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L89)

### `Spectral.restwav`

_No API documentation comment._

```zig
restwav: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L90)

### `Spectral.specsys`

_No API documentation comment._

```zig
specsys: RefFrame = .unknown
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L91)

### `Spectral.velosys`

_No API documentation comment._

```zig
velosys: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L92)

### `Spectral.fromHeader`

Find and parse the spectral axis of a header (the first axis whose `CTYPEi` is a
recognized spectral type). `error.BadWcs` if there is none.

```zig
pub fn fromHeader(a: Allocator, h: *const Header) (WcsError || std.mem.Allocator.Error)!Spectral
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L96)

### `Spectral.deinit`

Release the allocator-owned coordinate type and optional unit strings.

```zig
pub fn deinit(self: *Spectral, a: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L132)

### `Spectral.valueAt`

The spectral value at 1-based pixel `pix` along the axis (linear: `crval + cdelt*(pix −
crpix)`), in the axis's `CUNITi`.

```zig
pub fn valueAt(self: *const Spectral, pix: f64) f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L139)

### `Spectral.pixelAt`

The pixel for a given spectral value (inverse of `valueAt`).

```zig
pub fn pixelAt(self: *const Spectral, value: f64) WcsError!f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/spectral.zig#L144)

## `TimeCoords`

Global time-coordinate keywords (FR-WCS-4).

```zig
pub const TimeCoords = @import("wcs/time.zig").TimeCoords
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L156)

Resolved declaration:

```zig
pub const TimeCoords = struct { ... };
```

### `TimeCoords.timesys`

_No API documentation comment._

```zig
timesys: TimeSys = .unknown
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L384)

### `TimeCoords.trefpos`

_No API documentation comment._

```zig
trefpos: RefPos = .unknown
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L385)

### `TimeCoords.timeunit`

Time unit string (`TIMEUNIT`), default `s` per §9.2.2 (owned).

```zig
timeunit: ?[]u8 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L387)

### `TimeCoords.mjdref`

Reference epoch as an MJD, from `MJDREF` or `MJDREFI`+`MJDREFF` (Table 32).

```zig
mjdref: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L389)

### `TimeCoords.date_obs`

`DATE-OBS` parsed (Table 33).

```zig
date_obs: ?DateTime = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L391)

### `TimeCoords.mjd_obs`

`MJD-OBS`.

```zig
mjd_obs: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L393)

### `TimeCoords.tstart`

Exposure window relative to `MJDREF` (`TSTART`/`TSTOP`).

```zig
tstart: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L395)

### `TimeCoords.tstop`

_No API documentation comment._

```zig
tstop: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L396)

### `TimeCoords.timeoffs`

Time offset applied to all time values (`TIMEOFFS`, §9.2.4).

```zig
timeoffs: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L398)

### `TimeCoords.date_beg`

`DATE-BEG`/`DATE-AVG`/`DATE-END` parsed (Table 33).

```zig
date_beg: ?DateTime = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L400)

### `TimeCoords.date_avg`

_No API documentation comment._

```zig
date_avg: ?DateTime = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L401)

### `TimeCoords.date_end`

_No API documentation comment._

```zig
date_end: ?DateTime = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L402)

### `TimeCoords.mjd_beg`

`MJD-BEG`/`MJD-AVG`/`MJD-END`.

```zig
mjd_beg: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L404)

### `TimeCoords.mjd_avg`

_No API documentation comment._

```zig
mjd_avg: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L405)

### `TimeCoords.mjd_end`

_No API documentation comment._

```zig
mjd_end: ?f64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L406)

### `TimeCoords.fromHeader`

Parse the global time keywords from `h`.

```zig
pub fn fromHeader(a: Allocator, h: *const Header) std.mem.Allocator.Error!TimeCoords
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L409)

### `TimeCoords.toHeader`

Update the global time-coordinate cards into `h`, mirroring `fromHeader`: `TIMESYS`,
`TREFPOS`, `TIMEUNIT`, `MJDREFI`/`MJDREFF`, `TIMEOFFS`, the DATE/MJD observation
and exposure-window fields, `TSTART`, and `TSTOP`
(FR-WCS-4 SHOULD). Only fields that are set are written. The split `MJDREFI`/`MJDREFF`
pair preserves the full precision of `mjdref` and round-trips through `fromHeader`.

```zig
pub fn toHeader(self: *const TimeCoords, a: Allocator, h: *Header) (HeaderError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L475)

### `TimeCoords.writeTime`

Alias of `toHeader`: write the global time-coordinate cards into `h` (FR-WCS-4).

```zig
pub fn writeTime(self: *const TimeCoords, a: Allocator, h: *Header) (HeaderError || Allocator.Error)!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L498)

### `TimeCoords.deinit`

Release the optional allocator-owned time-unit string.

```zig
pub fn deinit(self: *TimeCoords, a: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L511)

## `DateTime`

FITS date/time + Julian-Date helpers (FR-UTL-1).

```zig
pub const DateTime = @import("wcs/time.zig").DateTime
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L160)

Resolved declaration:

```zig
pub const DateTime = struct { ... };
```

### `DateTime.year`

_No API documentation comment._

```zig
year: i32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L16)

### `DateTime.month`

_No API documentation comment._

```zig
month: u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L17)

### `DateTime.day`

_No API documentation comment._

```zig
day: u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L18)

### `DateTime.hour`

_No API documentation comment._

```zig
hour: u8 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L19)

### `DateTime.minute`

_No API documentation comment._

```zig
minute: u8 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L20)

### `DateTime.second`

_No API documentation comment._

```zig
second: u8 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L21)

### `DateTime.frac`

Fractional seconds in `[0, 1)`.

```zig
frac: f64 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L23)

### `DateTime.parse`

Parse a FITS date string. Accepts:
  - `yyyy-mm-dd`                         (date only)
  - `yyyy-mm-ddThh:mm:ss[.sss]`          (full ISO-8601)
  - `dd/mm/yy`                           (deprecated; year → 19yy, §4.4.2.1)
Malformed input returns `error.BadValueSyntax`.

```zig
pub fn parse(s: []const u8) HeaderError!DateTime
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L30)

### `DateTime.format`

Write the ISO-8601 representation. Fractional seconds are emitted (to millisecond
precision) only when nonzero, matching common FITS usage.

```zig
pub fn format(self: *const DateTime, w: *std.Io.Writer) std.Io.Writer.Error!void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L128)

### `DateTime.toJulianDate`

The Julian Date of this instant (Gregorian calendar; Fliegel–Van Flandern).

```zig
pub fn toJulianDate(self: *const DateTime) f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L153)

### `DateTime.toMjd`

The Modified Julian Date of this instant.

```zig
pub fn toMjd(self: *const DateTime) f64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L166)

### `DateTime.fromJulianDate`

Reconstruct a calendar date/time from a Julian Date (Gregorian; Richards' algorithm).
A non-finite or wildly out-of-range `jd` is `error.BadValueSyntax` rather than a panic:
the bare `@intFromFloat(@floor(jd+0.5))` below is illegal behavior (and aborts in safe
builds) for Inf/NaN or any value whose floor exceeds i64.

```zig
pub fn fromJulianDate(jd: f64) HeaderError!DateTime
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/wcs/time.zig#L174)

## `table_common`

Shared table column model: TFORM/TDISP parsing (FR-UTL-2).

```zig
pub const table_common = @import("table/common.zig")
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L162)

### `table_common.BinaryType`

Binary-table field type codes. The only valid `TFORMn` letters are `L X B I J K A E D C M
P Q`; the unsigned/signed CFITSIO tags `U/V/W/S` are surfaced by the table API but stored
on disk as `I/J/K/B` + `TZEROn`, so they are not represented here.

```zig
pub const BinaryType = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L15)

#### `table_common.BinaryType.logical`

_No API documentation comment._

```zig
logical
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L16)

#### `table_common.BinaryType.bit`

_No API documentation comment._

```zig
bit
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L17)

#### `table_common.BinaryType.byte`

_No API documentation comment._

```zig
byte
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L18)

#### `table_common.BinaryType.int16`

_No API documentation comment._

```zig
int16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L19)

#### `table_common.BinaryType.int32`

_No API documentation comment._

```zig
int32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L20)

#### `table_common.BinaryType.int64`

_No API documentation comment._

```zig
int64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L21)

#### `table_common.BinaryType.char`

_No API documentation comment._

```zig
char
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L22)

#### `table_common.BinaryType.float32`

_No API documentation comment._

```zig
float32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L23)

#### `table_common.BinaryType.float64`

_No API documentation comment._

```zig
float64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L24)

#### `table_common.BinaryType.complex32`

_No API documentation comment._

```zig
complex32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L25)

#### `table_common.BinaryType.complex64`

_No API documentation comment._

```zig
complex64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L26)

#### `table_common.BinaryType.vla32`

_No API documentation comment._

```zig
vla32
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L27)

#### `table_common.BinaryType.vla64`

_No API documentation comment._

```zig
vla64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L28)

#### `table_common.BinaryType.fromChar`

Map a `TFORM` letter to its type, or null if not a valid binary code.

```zig
pub fn fromChar(c: u8) ?BinaryType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L31)

#### `table_common.BinaryType.toChar`

The `TFORM` letter for this type.

```zig
pub fn toChar(self: BinaryType) u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L51)

#### `table_common.BinaryType.elemBytes`

Bytes per element (the on-disk size of one value). For `bit` this is meaningless (use
`BinTform.fieldBytes`); the descriptor sizes for `P`/`Q` are 8 and 16 respectively.

```zig
pub fn elemBytes(self: BinaryType) u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L71)

#### `table_common.BinaryType.isVla`

Whether this is a variable-length-array descriptor type.

```zig
pub fn isVla(self: BinaryType) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L82)

### `table_common.BinTform`

A parsed binary-table `TFORMn = rT[t(emax)]`.

```zig
pub const BinTform = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L88)

#### `table_common.BinTform.repeat`

Repeat count `r` (default 1; 0 accepted). For `bit` (`X`) this is the bit count.

```zig
repeat: u64 = 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L90)

#### `table_common.BinTform.type`

_No API documentation comment._

```zig
type: BinaryType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L91)

#### `table_common.BinTform.vla_elem`

For `P`/`Q`: the element type of the variable-length array (`t` in `rPt`).

```zig
vla_elem: ?BinaryType = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L93)

#### `table_common.BinTform.emax`

For `P`/`Q`: the optional declared maximum element count `(emax)`.

```zig
emax: ?u64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L95)

#### `table_common.BinTform.parse`

Parse a binary `TFORM` value (already unquoted/trimmed). Examples: `1J`, `8A`, `16X`,
`PB`, `1PE(52)`, `0K`. A `P`/`Q` leading repeat must be absent, 0, or 1 (FR-VLA-1).

```zig
pub fn parse(s_in: []const u8) TableError!BinTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L99)

#### `table_common.BinTform.fieldBytes`

Number of bytes this field occupies within a table row. `X` packs `repeat` bits into
`ceil(repeat/8)` bytes; `P`/`Q` occupy one descriptor (8 or 16 bytes); others occupy
`repeat × elemBytes`.

```zig
pub fn fieldBytes(self: BinTform) TableError!u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L144)

### `table_common.AsciiType`

ASCII-table field type codes.

```zig
pub const AsciiType = enum { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L160)

#### `table_common.AsciiType.char`

_No API documentation comment._

```zig
char
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L161)

#### `table_common.AsciiType.int`

_No API documentation comment._

```zig
int
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L162)

#### `table_common.AsciiType.fixed`

_No API documentation comment._

```zig
fixed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L163)

#### `table_common.AsciiType.exp_single`

_No API documentation comment._

```zig
exp_single
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L164)

#### `table_common.AsciiType.exp_double`

_No API documentation comment._

```zig
exp_double
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L165)

#### `table_common.AsciiType.fromChar`

Map an ASCII-table `TFORM` letter to its field type, or return `null`.

```zig
pub fn fromChar(c: u8) ?AsciiType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L168)

#### `table_common.AsciiType.toChar`

Return the ASCII-table `TFORM` letter for this field type.

```zig
pub fn toChar(self: AsciiType) u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L180)

### `table_common.AsciiTform`

A parsed ASCII-table `TFORMn = Tw[.d]`.

```zig
pub const AsciiTform = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L192)

#### `table_common.AsciiTform.type`

_No API documentation comment._

```zig
type: AsciiType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L193)

#### `table_common.AsciiTform.width`

_No API documentation comment._

```zig
width: u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L194)

#### `table_common.AsciiTform.decimals`

_No API documentation comment._

```zig
decimals: u8 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L195)

#### `table_common.AsciiTform.parse`

Parse an ASCII `TFORM` value. `A`/`I` take only a width; `F`/`E`/`D` take `w.d`.

```zig
pub fn parse(s_in: []const u8) TableError!AsciiTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L198)

### `table_common.asciiFieldRange`

The 0-based, end-exclusive byte range `[start, end)` a field with 1-based `TBCOLn` and
`width` occupies. `NAXIS1` MAY exceed `end` (gaps are legal, §7.2); callers validate
`end <= NAXIS1`.

```zig
pub fn asciiFieldRange(tbcol_1based: u64, width: u16) TableError!struct { start: u64, end: u64 }
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L224)

### `table_common.Tdisp`

A parsed `TDISPn` display format. Supports the common forms: `Aw`, `Lw`, `Iw[.m]`,
`Bw[.m]`, `Ow[.m]`, `Zw[.m]`, `Fw.d`, `Ew.d[Ee]`, `ENw.d`, `ESw.d`, `Gw.d[Ee]`,
`Dw.d[Ee]`. Used by TDISP rendering (FR-UTL-5).

```zig
pub const Tdisp = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L236)

#### `table_common.Tdisp.code`

Display code letters (e.g. "I", "F", "EN", "ES", "E", "G", "D", "A", "L", "B", "O", "Z").

```zig
code: [2]u8 = .{ 0, 0 }
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L238)

#### `table_common.Tdisp.code_len`

_No API documentation comment._

```zig
code_len: u8 = 1
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L239)

#### `table_common.Tdisp.width`

_No API documentation comment._

```zig
width: u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L240)

#### `table_common.Tdisp.decimals`

_No API documentation comment._

```zig
decimals: u8 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L241)

#### `table_common.Tdisp.min_digits`

Minimum digit count (the `.m` of integer formats), 0 if unspecified.

```zig
min_digits: u8 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L243)

#### `table_common.Tdisp.exp_digits`

Exponent digit count (the `Ee` suffix), 0 if unspecified.

```zig
exp_digits: u8 = 0
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L245)

#### `table_common.Tdisp.codeText`

Return the parsed `TDISP` format code without unused buffer bytes.

```zig
pub fn codeText(self: *const Tdisp) []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L248)

#### `table_common.Tdisp.parse`

Parse a FITS `TDISP` display format, including width, precision, and exponent digits.

```zig
pub fn parse(s_in: []const u8) TableError!Tdisp
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L253)

### `table_common.displayWidth`

The display width of a `TDISP` format — the field width `w` (≡ CFITSIO
`fits_get_col_display_width`).

```zig
pub fn displayWidth(disp: Tdisp) u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L304)

### `table_common.renderFloat`

Render a floating value per `disp` (`F`/`E`/`D`/`G`/`EN`/`ES`) right-justified into `out`,
returning the used slice. `error.BadTform` if `out` is too small for the field width.

`F` is fixed-point. `E`/`D`/`ES` are scientific with a normalised `1 <= |mantissa| < 10`
mantissa (`D` writes a `D` exponent letter). `EN` is engineering notation: the exponent is a
multiple of three and `1 <= |mantissa| < 1000`. `G` selects fixed or scientific by magnitude
(Table 20). When `disp.exp_digits` is nonzero the exponent is zero-padded to exactly that many
digits (the `Ee` suffix); otherwise it is at least two digits.

```zig
pub fn renderFloat(disp: Tdisp, out: []u8, v: f64) error{BadTform}![]const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L316)

### `table_common.renderInt`

Render an integer value per `disp` (`I`/`B`/`O`/`Z` with optional minimum digits `.m`)
right-justified into `out`.

```zig
pub fn renderInt(disp: Tdisp, out: []u8, v: i64) error{BadTform}![]const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L401)

### `table_common.renderString`

Render a string value per an `Aw` `disp`, left-justified and blank-padded into `out`.

```zig
pub fn renderString(disp: Tdisp, out: []u8, s: []const u8) error{BadTform}![]const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/table/common.zig#L434)

## `FileSpec`

Parsed/programmatic file selection: path + HDU + image section (FR-EFN-1..5).

```zig
pub const FileSpec = filename_mod.FileSpec
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L167)

Resolved declaration:

```zig
pub const FileSpec = struct { ... };
```

### `FileSpec.path`

The filesystem path (text before the first `[`), owned.

```zig
path: []const u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L105)

### `FileSpec.hdu_index`

1-based HDU number (CFITSIO bracket `n` ⇒ `n + 1`); null if unset.

```zig
hdu_index: ?usize = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L107)

### `FileSpec.extname`

`EXTNAME` to select (owned), case sensitivity is the navigator's concern; null if unset.

```zig
extname: ?[]const u8 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L109)

### `FileSpec.extver`

`EXTVER` paired with `extname`; null means "any version".

```zig
extver: ?i64 = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L111)

### `FileSpec.section`

Image section to read; null means the whole array.

```zig
section: ?Section = null
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L113)

### `FileSpec.deinit`

Release every owned allocation. Safe on both `parse` and `build` products.

```zig
pub fn deinit(self: *FileSpec, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L116)

### `FileSpec.eql`

Value equality across every field (used to prove the DSL and the programmatic builder
produce identical specs, `FR-EFN-5`). Slices compare by content, not identity.

```zig
pub fn eql(a: FileSpec, b: FileSpec) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L129)

## `Section`

A 0-based inclusive image section (maps to `ImageView.readSection`).

```zig
pub const Section = filename_mod.Section
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L169)

Resolved declaration:

```zig
pub const Section = struct { ... };
```

### `Section.lower`

_No API documentation comment._

```zig
lower: []u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L87)

### `Section.upper`

_No API documentation comment._

```zig
upper: []u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L88)

### `Section.stride`

_No API documentation comment._

```zig
stride: []u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L89)

### `Section.eql`

Element-wise equality (same rank and identical bounds/stride).

```zig
pub fn eql(a: Section, b: Section) bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/filename.zig#L92)

## `parseFileSpec`

Parse a CFITSIO-style extended filename into a `FileSpec`.

```zig
pub const parseFileSpec = filename_mod.parse
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L171)

Resolved declaration:

```zig
pub fn parse(alloc: Allocator, name: []const u8) ParseError!FileSpec
```

## `buildFileSpec`

Build a `FileSpec` programmatically (the non-DSL path, FR-EFN-5).

```zig
pub const buildFileSpec = filename_mod.build
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L173)

Resolved declaration:

```zig
pub fn build(alloc: Allocator, in: Builder) Allocator.Error!FileSpec
```

## `buildFromTemplate`

Build a FITS file from a CFITSIO-style ASCII header template (FR-TPL-1).

```zig
pub const buildFromTemplate = template_mod.buildFromTemplate
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L178)

Resolved declaration:

```zig
pub fn buildFromTemplate(alloc: Allocator, dev: Device, text: []const u8, opts: TemplateOpts) FitsError!Fits
```

## `TemplateOpts`

Options for the template loader.

```zig
pub const TemplateOpts = template_mod.TemplateOpts
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L180)

Resolved declaration:

```zig
pub const TemplateOpts = struct { ... };
```

### `TemplateOpts.open`

Passed straight to `Fits.create` for the new file.

```zig
open: OpenOpts = .{}
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/template.zig#L66)

## `GroupTable`

Read/edit FITS grouping BINTABLEs and resolve membership (FR-GRP-1/2).

```zig
pub const GroupTable = group_table_mod.GroupTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L185)

Resolved declaration:

```zig
pub const GroupTable = struct { ... };
```

### `GroupTable.table`

The underlying binary-table view (owns the column descriptors).

```zig
table: BinTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L80)

### `GroupTable.col_xtension`

_No API documentation comment._

```zig
col_xtension: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L81)

### `GroupTable.col_name`

_No API documentation comment._

```zig
col_name: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L82)

### `GroupTable.col_version`

_No API documentation comment._

```zig
col_version: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L83)

### `GroupTable.col_position`

_No API documentation comment._

```zig
col_position: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L84)

### `GroupTable.col_uri_type`

_No API documentation comment._

```zig
col_uri_type: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L85)

### `GroupTable.col_location`

_No API documentation comment._

```zig
col_location: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L86)

### `GroupTable.of`

Wrap an existing grouping `BINTABLE` HDU, resolving whichever standard member columns are
present. `error.WrongHduType` if `hdu` is not a binary table, or if it carries none of the
`MEMBER_*` identity columns (so it is not a grouping table at all).

```zig
pub fn of(fits: *Fits, hdu: *Hdu) GroupError!GroupTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L91)

### `GroupTable.create`

Create a new, empty grouping `BINTABLE` (appended after the last HDU) with the canonical
member columns and an optional `GRPNAME`. Returns the wrapped view (FR-GRP-2).

```zig
pub fn create(fits: *Fits, name: ?[]const u8) GroupError!GroupTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L101)

### `GroupTable.deinit`

Release the owned column descriptors of the underlying table.

```zig
pub fn deinit(self: *GroupTable, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L122)

### `GroupTable.memberCount`

Number of member rows (`NAXIS2`).

```zig
pub fn memberCount(self: *const GroupTable) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L127)

### `GroupTable.position`

The 1-based HDU position of this grouping table within its file (forces a full scan).

```zig
pub fn position(self: *GroupTable) GroupError!usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L132)

### `GroupTable.groupName`

The grouping table's `GRPNAME` (owned, caller frees), or `null` when absent.

```zig
pub fn groupName(self: *const GroupTable, alloc: Allocator) GroupError!?[]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L139)

### `GroupTable.memberName`

The `MEMBER_NAME` of `row` (owned, trailing blanks trimmed), or `null` if the column is
absent or the cell is blank.

```zig
pub fn memberName(self: *GroupTable, alloc: Allocator, row: u64) GroupError!?[]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L150)

### `GroupTable.memberPosition`

The `MEMBER_POSITION` of `row` (1-based), or `null` if the column is absent.

```zig
pub fn memberPosition(self: *GroupTable, row: u64) GroupError!?i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L161)

### `GroupTable.resolveMember`

Resolve `row` to the actual member `*Hdu` in the same `Fits`, or `null` for an unresolved
or inter-file member (FR-GRP-1). Tries `MEMBER_POSITION` first, then `EXTNAME`/`EXTVER`.

```zig
pub fn resolveMember(self: *GroupTable, row: u64) GroupError!?*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L168)

### `GroupTable.members`

Resolve every member row to a `*Hdu`, returning an owned slice (caller frees) of the
resolvable in-file members in row order. Unresolved/inter-file rows are skipped.

```zig
pub fn members(self: *GroupTable, alloc: Allocator) GroupError![]*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L224)

### `GroupTable.addMember`

Add `member` to the group (FR-GRP-2): append a row whose `MEMBER_*` cells describe the
member, and add a `GRPIDn` keyword to the member's header pointing at this grouping table.
Returns the new 0-based row index. `error.NotWritable` on a read-only handle.

```zig
pub fn addMember(self: *GroupTable, member: *Hdu) GroupError!u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L237)

### `GroupTable.removeMember`

Remove `member` from the group (FR-GRP-2): delete its row and the matching `GRPIDn`/`GRPLCn`
keywords from the member's header. Returns `true` if a member row was found and removed.
`error.NotWritable` on a read-only handle.

```zig
pub fn removeMember(self: *GroupTable, member: *Hdu) GroupError!bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L276)

## `group_table`

Grouping-table convenience namespace (link helpers, `groupsOf`).

```zig
pub const group_table = group_table_mod
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/root.zig#L187)

### `group_table.GroupError`

The error set produced by grouping-table operations. `binary.OpenError` already unions
`TableError`/`StructError`/`IoError`/`ConvError`/`ValueError`/`HeaderError`/`LimitError`/
`Allocator.Error`, which is a superset of `Fits.FitsError` and `binary.AccessError`, so it is
the single set every routine here may return.

```zig
pub const GroupError = binary.OpenError
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L46)

Resolved declaration:

```zig
pub const OpenError = errors.TableError || errors.StructError || errors.IoError ||
    errors.ConvError || errors.ValueError || errors.HeaderError || errors.LimitError ||
    Allocator.Error
```

#### `group_table.GroupError.NoSuchColumn`

_Error member._

```zig
error.NoSuchColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L64)

#### `group_table.GroupError.AmbiguousColumn`

_Error member._

```zig
error.AmbiguousColumn
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L65)

#### `group_table.GroupError.BadTform`

_Error member._

```zig
error.BadTform
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L66)

#### `group_table.GroupError.BadTdim`

_Error member._

```zig
error.BadTdim
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L67)

#### `group_table.GroupError.BadTbcol`

_Error member._

```zig
error.BadTbcol
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L68)

#### `group_table.GroupError.RowOutOfRange`

_Error member._

```zig
error.RowOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L69)

#### `group_table.GroupError.CellOutOfRange`

_Error member._

```zig
error.CellOutOfRange
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L70)

#### `group_table.GroupError.BadDescriptor`

_Error member._

```zig
error.BadDescriptor
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L71)

#### `group_table.GroupError.HeapOverflow`

_Error member._

```zig
error.HeapOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L72)

#### `group_table.GroupError.MissingRequiredKeyword`

_Error member._

```zig
error.MissingRequiredKeyword
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L53)

#### `group_table.GroupError.KeywordOrder`

_Error member._

```zig
error.KeywordOrder
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L54)

#### `group_table.GroupError.BadBitpix`

_Error member._

```zig
error.BadBitpix
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L55)

#### `group_table.GroupError.BadNaxis`

_Error member._

```zig
error.BadNaxis
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L56)

#### `group_table.GroupError.BadDimensions`

_Error member._

```zig
error.BadDimensions
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L57)

#### `group_table.GroupError.WrongHduType`

_Error member._

```zig
error.WrongHduType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L58)

#### `group_table.GroupError.BadExtension`

_Error member._

```zig
error.BadExtension
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L59)

#### `group_table.GroupError.EndOfStream`

_Error member._

```zig
error.EndOfStream
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L12)

#### `group_table.GroupError.ReadFailed`

_Error member._

```zig
error.ReadFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L13)

#### `group_table.GroupError.WriteFailed`

_Error member._

```zig
error.WriteFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L14)

#### `group_table.GroupError.SeekFailed`

_Error member._

```zig
error.SeekFailed
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L15)

#### `group_table.GroupError.Unseekable`

_Error member._

```zig
error.Unseekable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L16)

#### `group_table.GroupError.NotWritable`

_Error member._

```zig
error.NotWritable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L17)

#### `group_table.GroupError.DeviceFull`

_Error member._

```zig
error.DeviceFull
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L18)

#### `group_table.GroupError.BlockMisaligned`

_Error member._

```zig
error.BlockMisaligned
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L19)

#### `group_table.GroupError.Overflow`

_Error member._

```zig
error.Overflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L77)

#### `group_table.GroupError.PrecisionLoss`

_Error member._

```zig
error.PrecisionLoss
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L78)

#### `group_table.GroupError.NotRepresentable`

_Error member._

```zig
error.NotRepresentable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L79)

#### `group_table.GroupError.NanToInt`

_Error member._

```zig
error.NanToInt
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L80)

#### `group_table.GroupError.WrongValueType`

_Error member._

```zig
error.WrongValueType
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L46)

#### `group_table.GroupError.ValueUndefined`

_Error member._

```zig
error.ValueUndefined
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L47)

#### `group_table.GroupError.KeywordNotFound`

_Error member._

```zig
error.KeywordNotFound
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L48)

#### `group_table.GroupError.NonAsciiInHeader`

_Error member._

```zig
error.NonAsciiInHeader
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L24)

#### `group_table.GroupError.BadKeywordName`

_Error member._

```zig
error.BadKeywordName
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L25)

#### `group_table.GroupError.BadValueSyntax`

_Error member._

```zig
error.BadValueSyntax
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L26)

#### `group_table.GroupError.UnterminatedString`

_Error member._

```zig
error.UnterminatedString
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L27)

#### `group_table.GroupError.MissingEnd`

_Error member._

```zig
error.MissingEnd
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L28)

#### `group_table.GroupError.BadContinue`

_Error member._

```zig
error.BadContinue
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L29)

#### `group_table.GroupError.CardOverflow`

_Error member._

```zig
error.CardOverflow
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L30)

#### `group_table.GroupError.LimitExceeded`

_Error member._

```zig
error.LimitExceeded
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/errors.zig#L107)

### `group_table.GroupLink`

One member-side linkage read from an HDU's header (`GRPIDn` and its optional `GRPLCn`).

```zig
pub const GroupLink = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L49)

#### `group_table.GroupLink.grpid`

The `GRPIDn` value: positive ⇒ in-file group at that 1-based HDU position; negative ⇒
inter-file link keyed by `location`.

```zig
grpid: i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L52)

#### `group_table.GroupLink.location`

Owned `GRPLCn` location URI (caller frees), or `null` for an in-file link.

```zig
location: ?[]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L54)

### `group_table.freeGroupLinks`

Free a slice returned by `groupsOf` (each owned `location` then the slice itself).

```zig
pub fn freeGroupLinks(alloc: Allocator, links: []GroupLink) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L58)

### `group_table.GroupTable`

A view over a grouping `BINTABLE`: the underlying `BinTable` plus the resolved (optional)
member-column indices.

```zig
pub const GroupTable = struct { ... };
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L78)

#### `group_table.GroupTable.table`

The underlying binary-table view (owns the column descriptors).

```zig
table: BinTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L80)

#### `group_table.GroupTable.col_xtension`

_No API documentation comment._

```zig
col_xtension: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L81)

#### `group_table.GroupTable.col_name`

_No API documentation comment._

```zig
col_name: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L82)

#### `group_table.GroupTable.col_version`

_No API documentation comment._

```zig
col_version: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L83)

#### `group_table.GroupTable.col_position`

_No API documentation comment._

```zig
col_position: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L84)

#### `group_table.GroupTable.col_uri_type`

_No API documentation comment._

```zig
col_uri_type: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L85)

#### `group_table.GroupTable.col_location`

_No API documentation comment._

```zig
col_location: ?u16
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L86)

#### `group_table.GroupTable.of`

Wrap an existing grouping `BINTABLE` HDU, resolving whichever standard member columns are
present. `error.WrongHduType` if `hdu` is not a binary table, or if it carries none of the
`MEMBER_*` identity columns (so it is not a grouping table at all).

```zig
pub fn of(fits: *Fits, hdu: *Hdu) GroupError!GroupTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L91)

#### `group_table.GroupTable.create`

Create a new, empty grouping `BINTABLE` (appended after the last HDU) with the canonical
member columns and an optional `GRPNAME`. Returns the wrapped view (FR-GRP-2).

```zig
pub fn create(fits: *Fits, name: ?[]const u8) GroupError!GroupTable
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L101)

#### `group_table.GroupTable.deinit`

Release the owned column descriptors of the underlying table.

```zig
pub fn deinit(self: *GroupTable, alloc: Allocator) void
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L122)

#### `group_table.GroupTable.memberCount`

Number of member rows (`NAXIS2`).

```zig
pub fn memberCount(self: *const GroupTable) u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L127)

#### `group_table.GroupTable.position`

The 1-based HDU position of this grouping table within its file (forces a full scan).

```zig
pub fn position(self: *GroupTable) GroupError!usize
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L132)

#### `group_table.GroupTable.groupName`

The grouping table's `GRPNAME` (owned, caller frees), or `null` when absent.

```zig
pub fn groupName(self: *const GroupTable, alloc: Allocator) GroupError!?[]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L139)

#### `group_table.GroupTable.memberName`

The `MEMBER_NAME` of `row` (owned, trailing blanks trimmed), or `null` if the column is
absent or the cell is blank.

```zig
pub fn memberName(self: *GroupTable, alloc: Allocator, row: u64) GroupError!?[]u8
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L150)

#### `group_table.GroupTable.memberPosition`

The `MEMBER_POSITION` of `row` (1-based), or `null` if the column is absent.

```zig
pub fn memberPosition(self: *GroupTable, row: u64) GroupError!?i64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L161)

#### `group_table.GroupTable.resolveMember`

Resolve `row` to the actual member `*Hdu` in the same `Fits`, or `null` for an unresolved
or inter-file member (FR-GRP-1). Tries `MEMBER_POSITION` first, then `EXTNAME`/`EXTVER`.

```zig
pub fn resolveMember(self: *GroupTable, row: u64) GroupError!?*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L168)

#### `group_table.GroupTable.members`

Resolve every member row to a `*Hdu`, returning an owned slice (caller frees) of the
resolvable in-file members in row order. Unresolved/inter-file rows are skipped.

```zig
pub fn members(self: *GroupTable, alloc: Allocator) GroupError![]*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L224)

#### `group_table.GroupTable.addMember`

Add `member` to the group (FR-GRP-2): append a row whose `MEMBER_*` cells describe the
member, and add a `GRPIDn` keyword to the member's header pointing at this grouping table.
Returns the new 0-based row index. `error.NotWritable` on a read-only handle.

```zig
pub fn addMember(self: *GroupTable, member: *Hdu) GroupError!u64
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L237)

#### `group_table.GroupTable.removeMember`

Remove `member` from the group (FR-GRP-2): delete its row and the matching `GRPIDn`/`GRPLCn`
keywords from the member's header. Returns `true` if a member row was found and removed.
`error.NotWritable` on a read-only handle.

```zig
pub fn removeMember(self: *GroupTable, member: *Hdu) GroupError!bool
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L276)

### `group_table.groupsOf`

Read all member-side group linkages (`GRPIDn`/`GRPLCn`) from `hdu`'s header (FR-GRP-1).
Returns an owned slice (free with `freeGroupLinks`). Scans `n = 1..999` and collects every
present `GRPIDn`.

```zig
pub fn groupsOf(alloc: Allocator, hdu: *const Hdu) GroupError![]GroupLink
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L380)

### `group_table.resolveGroupLink`

Resolve an in-file `GroupLink` (positive `grpid`, no `location`) to the grouping-table `*Hdu`,
or `null` for an inter-file or out-of-range link (forces a full scan).

```zig
pub fn resolveGroupLink(fits: *Fits, link: GroupLink) GroupError!?*Hdu
```

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/src/group_table.zig#L408)

