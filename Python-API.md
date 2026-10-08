<!-- zigfitsio-api-reference: tag=v0.2.0 sha=adb3d10bbf8f152634d91db99e66fa14b8cc149a; do not edit -->

# Python API

> Generated from the public ``zigfitsio.__all__`` contract. Do not edit this page by hand.

Release: **v0.2.0**  
Source commit: [`adb3d10bbf8f152634d91db99e66fa14b8cc149a`](https://github.com/anhydrous99/zigfitsio/tree/adb3d10bbf8f152634d91db99e66fa14b8cc149a)

The high-level API is NumPy-first. The direct ctypes ABI is documented in [Python low-level API](Python-API-Low-Level).

## Public exports

| Name | Kind | Summary |
| --- | --- | --- |
| [`open`](#py-zigfitsio-open) | function | Open a FITS file. |
| [`from_bytes`](#py-zigfitsio-from-bytes) | function | Open a FITS file held in a Python ``bytes`` object. |
| [`getdata`](#py-zigfitsio-getdata) | function | Read extension data, optionally returning ``(data, header)``. |
| [`getheader`](#py-zigfitsio-getheader) | function | Read and return the header for extension ``ext``. |
| [`getval`](#py-zigfitsio-getval) | function | Read one header keyword value from extension ``ext``. |
| [`writeto`](#py-zigfitsio-writeto) | function | Write ``data`` and an optional header as a primary HDU. |
| [`verify`](#py-zigfitsio-verify) | function | Run the fitsverify-style structural pass; return a list of `Finding`. |
| [`HDUList`](#py-zigfitsio-hdulist) | class | A sequence of HDUs. |
| [`PrimaryHDU`](#py-zigfitsio-primaryhdu) | class | The primary image HDU at the start of a FITS file. |
| [`ImageHDU`](#py-zigfitsio-imagehdu) | class | An image HDU (or extension). |
| [`CompImageHDU`](#py-zigfitsio-compimagehdu) | class | A tile-compressed image. |
| [`BinTableHDU`](#py-zigfitsio-bintablehdu) | class | A FITS binary-table HDU with NumPy structured-array data. |
| [`AsciiTableHDU`](#py-zigfitsio-asciitablehdu) | class | A FITS ASCII-table HDU with NumPy structured-array data. |
| [`Column`](#py-zigfitsio-column) | class | A table column specification (name + FITS ``format`` + optional data/unit). |
| [`Header`](#py-zigfitsio-header) | class | An ordered, case-insensitive collection of FITS keyword records. |
| [`Finding`](#py-zigfitsio-finding) | class | One structural validation finding. |
| [`FitsError`](#py-zigfitsio-fitserror) | exception | Base class for all errors from the FITS library. |
| [`FitsIOError`](#py-zigfitsio-fitsioerror) | exception | An error while opening, reading, writing, or flushing FITS storage. |
| [`FitsHeaderError`](#py-zigfitsio-fitsheadererror) | exception | A FITS header or keyword is invalid. |
| [`FitsTableError`](#py-zigfitsio-fitstableerror) | exception | A FITS table operation or column definition is invalid. |
| [`FitsTypeError`](#py-zigfitsio-fitstypeerror) | exception | A requested FITS or host-language datatype is unsupported. |
| [`FitsWcsError`](#py-zigfitsio-fitswcserror) | exception | A world-coordinate-system transform or definition is invalid. |
| [`KeywordNotFound`](#py-zigfitsio-keywordnotfound) | exception | A header keyword does not exist (status 202). |
| [`lowlevel`](#py-zigfitsio-lowlevel) | module | Low-level ctypes bindings for the ``zigfitsio_capi`` C ABI. |
| [`__version__`](#py-zigfitsio-version) | variable | Version reported by the loaded zigfitsio native library. |

## Reference

<a id="py-zigfitsio-open"></a>
### open

```python
open(path, mode: str = 'readonly', opts: ll.ZfOpenOpts | None = None) -> HDUList
```

Open a FITS file. ``mode``: ``"readonly"``, ``"update"`` (read-write), or ``"append"``.
``path`` may be a str or an ``os.PathLike`` (e.g. ``pathlib.Path``).

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2015)

<a id="py-zigfitsio-from-bytes"></a>
### from_bytes

```python
from_bytes(data: bytes, mode: str = 'readonly') -> HDUList
```

Open a FITS file held in a Python ``bytes`` object.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2043)

<a id="py-zigfitsio-getdata"></a>
### getdata

```python
getdata(path: str, ext: int = 0, header: bool = False)
```

Read extension data, optionally returning ``(data, header)``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2058)

<a id="py-zigfitsio-getheader"></a>
### getheader

```python
getheader(path: str, ext: int = 0) -> Header
```

Read and return the header for extension ``ext``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2051)

<a id="py-zigfitsio-getval"></a>
### getval

```python
getval(path: str, keyword: str, ext: int = 0)
```

Read one header keyword value from extension ``ext``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2075)

<a id="py-zigfitsio-writeto"></a>
### writeto

```python
writeto(path: str, data, header: Header | None = None, overwrite: bool = False, checksum: bool = False)
```

Write ``data`` and an optional header as a primary HDU.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2082)

<a id="py-zigfitsio-verify"></a>
### verify

```python
verify(source) -> list[Finding]
```

Run the fitsverify-style structural pass; return a list of `Finding`.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2106)

<a id="py-zigfitsio-hdulist"></a>
### HDUList

```python
class HDUList(list)
HDUList(hdus = None)
```

A sequence of HDUs. Open one with `open`, or build one for writing from HDU objects.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1642)

<a id="py-zigfitsio-hdulist-getitem"></a>
#### HDUList.__getitem__

```python
HDUList.__getitem__(key)
```

Select an HDU by integer/slice or by case-insensitive extension name.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1703)

<a id="py-zigfitsio-hdulist-info"></a>
#### HDUList.info

```python
HDUList.info()
```

Return a compact, one-line-per-HDU summary.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1713)

<a id="py-zigfitsio-hdulist-flush"></a>
#### HDUList.flush

```python
HDUList.flush()
```

Persist pending changes to an attached writable FITS file.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1722)

<a id="py-zigfitsio-hdulist-close"></a>
#### HDUList.close

```python
HDUList.close()
```

Flush writable changes and release the underlying FITS handle.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1917)

<a id="py-zigfitsio-hdulist-enter"></a>
#### HDUList.__enter__

```python
HDUList.__enter__()
```

Return this open HDU list for use as a context manager.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1931)

<a id="py-zigfitsio-hdulist-exit"></a>
#### HDUList.__exit__

```python
HDUList.__exit__(*exc)
```

Close the file handle when leaving a context-manager block.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1936)

<a id="py-zigfitsio-hdulist-writeto"></a>
#### HDUList.writeto

```python
HDUList.writeto(path, overwrite: bool = False, checksum: bool = False)
```

Write the HDU sequence atomically to ``path``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1949)

<a id="py-zigfitsio-hdulist-to-bytes"></a>
#### HDUList.to_bytes

```python
HDUList.to_bytes() -> bytes
```

Serialize the HDU list to an in-memory FITS byte string.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1981)

<a id="py-zigfitsio-primaryhdu"></a>
### PrimaryHDU

```python
class PrimaryHDU(ImageHDU)
PrimaryHDU(data = None, header: Header | None = None, name: str | None = None)
```

The primary image HDU at the start of a FITS file.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1039)

<a id="py-zigfitsio-imagehdu"></a>
### ImageHDU

```python
class ImageHDU
ImageHDU(data = None, header: Header | None = None, name: str | None = None)
```

An image HDU (or extension). ``.data`` is a lazily-read NumPy array.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L852)

<a id="py-zigfitsio-imagehdu-is-image"></a>
#### ImageHDU.is_image

```python
ImageHDU.is_image = True
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L855)

<a id="py-zigfitsio-imagehdu-data"></a>
#### ImageHDU.data

```python
ImageHDU.data  # readable and writable
```

The lazily loaded image as a native-endian NumPy array, or ``None``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L859)

<a id="py-zigfitsio-imagehdu-shape"></a>
#### ImageHDU.shape

```python
ImageHDU.shape
```

The image array shape, or ``None`` for an empty HDU.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L882)

<a id="py-zigfitsio-imagehdu-pix2world"></a>
#### ImageHDU.pix2world

```python
ImageHDU.pix2world(x: float, y: float, alt: str = ' ')
```

Convert one-based longitude- and latitude-axis pixels to celestial coordinates.

``x`` is the longitude-axis pixel and ``y`` the latitude-axis pixel; those axes need
not be FITS Axes 1 and 2.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L938)

<a id="py-zigfitsio-imagehdu-world2pix"></a>
#### ImageHDU.world2pix

```python
ImageHDU.world2pix(lon: float, lat: float, alt: str = ' ')
```

Convert celestial coordinates to one-based longitude- and latitude-axis pixels.

The returned pair is ordered longitude-axis pixel then latitude-axis pixel; those axes
need not be FITS Axes 1 and 2.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L951)

<a id="py-zigfitsio-imagehdu-header"></a>
#### ImageHDU.header

```python
ImageHDU.header: Header
```

Public property inherited from ``_HDU``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L757)

<a id="py-zigfitsio-imagehdu-name"></a>
#### ImageHDU.name

```python
ImageHDU.name: str
```

Public property inherited from ``_HDU``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L839)

<a id="py-zigfitsio-compimagehdu"></a>
### CompImageHDU

```python
class CompImageHDU(ImageHDU)
CompImageHDU(data = None, header = None, name = None, compression = 'RICE_1', tile = None, quantize = None, quantize_level = None, hcomp_scale = 0.0, hcomp_smooth = False)
```

A tile-compressed image. Reading is transparent; writing uses the codec in ``_comp``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1045)

<a id="py-zigfitsio-bintablehdu"></a>
### BinTableHDU

```python
class BinTableHDU
BinTableHDU(data = None, header: Header | None = None, name: str | None = None)
```

A FITS binary-table HDU with NumPy structured-array data.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1625)

<a id="py-zigfitsio-bintablehdu-data"></a>
#### BinTableHDU.data

```python
BinTableHDU.data  # readable and writable
```

The lazily loaded table as a NumPy structured array, or ``None``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1126)

<a id="py-zigfitsio-bintablehdu-columns"></a>
#### BinTableHDU.columns

```python
BinTableHDU.columns
```

Return the table's column names or detached `Column` specifications.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1229)

<a id="py-zigfitsio-bintablehdu-from-columns"></a>
#### BinTableHDU.from_columns

```python
BinTableHDU.from_columns(columns: Sequence[Column], nrows: int | None = None, name: str | None = None)
```

Build a detached table HDU from `Column` specifications.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1606)

<a id="py-zigfitsio-bintablehdu-is-image"></a>
#### BinTableHDU.is_image

```python
BinTableHDU.is_image = False
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L723)

<a id="py-zigfitsio-bintablehdu-header"></a>
#### BinTableHDU.header

```python
BinTableHDU.header: Header
```

Public property inherited from ``_HDU``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L757)

<a id="py-zigfitsio-bintablehdu-name"></a>
#### BinTableHDU.name

```python
BinTableHDU.name: str
```

Public property inherited from ``_HDU``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L839)

<a id="py-zigfitsio-asciitablehdu"></a>
### AsciiTableHDU

```python
class AsciiTableHDU
AsciiTableHDU(data = None, header: Header | None = None, name: str | None = None)
```

A FITS ASCII-table HDU with NumPy structured-array data.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1632)

<a id="py-zigfitsio-asciitablehdu-data"></a>
#### AsciiTableHDU.data

```python
AsciiTableHDU.data  # readable and writable
```

The lazily loaded table as a NumPy structured array, or ``None``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1126)

<a id="py-zigfitsio-asciitablehdu-columns"></a>
#### AsciiTableHDU.columns

```python
AsciiTableHDU.columns
```

Return the table's column names or detached `Column` specifications.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1229)

<a id="py-zigfitsio-asciitablehdu-from-columns"></a>
#### AsciiTableHDU.from_columns

```python
AsciiTableHDU.from_columns(columns: Sequence[Column], nrows: int | None = None, name: str | None = None)
```

Build a detached table HDU from `Column` specifications.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L1606)

<a id="py-zigfitsio-asciitablehdu-is-image"></a>
#### AsciiTableHDU.is_image

```python
AsciiTableHDU.is_image = False
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L723)

<a id="py-zigfitsio-asciitablehdu-header"></a>
#### AsciiTableHDU.header

```python
AsciiTableHDU.header: Header
```

Public property inherited from ``_HDU``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L757)

<a id="py-zigfitsio-asciitablehdu-name"></a>
#### AsciiTableHDU.name

```python
AsciiTableHDU.name: str
```

Public property inherited from ``_HDU``.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L839)

<a id="py-zigfitsio-column"></a>
### Column

```python
class Column
Column(name: str, format: str, array = None, unit: str | None = None)
```

A table column specification (name + FITS ``format`` + optional data/unit).

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L679)

<a id="py-zigfitsio-column-name"></a>
#### Column.name

```python
Column.name
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L683)

<a id="py-zigfitsio-column-format"></a>
#### Column.format

```python
Column.format
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L684)

<a id="py-zigfitsio-column-unit"></a>
#### Column.unit

```python
Column.unit
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L685)

<a id="py-zigfitsio-column-array"></a>
#### Column.array

```python
Column.array
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L686)

<a id="py-zigfitsio-header"></a>
### Header

```python
class Header
Header()
```

An ordered, case-insensitive collection of FITS keyword records.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L35)

<a id="py-zigfitsio-header-contains"></a>
#### Header.__contains__

```python
Header.__contains__(key: str) -> bool
```

Return whether a valued or commentary keyword is present.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L73)

<a id="py-zigfitsio-header-getitem"></a>
#### Header.__getitem__

```python
Header.__getitem__(key: str) -> Any
```

Return a keyword value or a mutable commentary-card view.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L81)

<a id="py-zigfitsio-header-get"></a>
#### Header.get

```python
Header.get(key: str, default: Any = None) -> Any
```

Return a keyword value, or ``default`` when it is absent.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L93)

<a id="py-zigfitsio-header-setitem"></a>
#### Header.__setitem__

```python
Header.__setitem__(key: str, value: Any) -> None
```

Insert or replace a keyword, persisting it when attached to a writable file.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L101)

<a id="py-zigfitsio-header-delitem"></a>
#### Header.__delitem__

```python
Header.__delitem__(key: str) -> None
```

Delete a valued keyword or every card for a commentary keyword.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L131)

<a id="py-zigfitsio-header-edit"></a>
#### Header.edit

```python
Header.edit()
```

Stage header mutations and persist them with one Zig validation/commit batch.

Outside this context, attached writable headers retain their eager persistence behavior.
If the body or commit raises, the Python card list is restored. Validation and revision
failures happen before disk mutation; device failures use best-effort disk rollback rather
than crash-safe journaling. Nested contexts share the outer transaction rather than creating
savepoints. Detached/read-only headers use the same local staging semantics and are marked
dirty once.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L207)

<a id="py-zigfitsio-header-add-comment"></a>
#### Header.add_comment

```python
Header.add_comment(value: Any) -> None
```

Append a COMMENT card (astropy-compatible). Long text spans multiple cards.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L243)

<a id="py-zigfitsio-header-add-history"></a>
#### Header.add_history

```python
Header.add_history(value: Any) -> None
```

Append a HISTORY card (astropy-compatible). Long text spans multiple cards.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L247)

<a id="py-zigfitsio-header-iter"></a>
#### Header.__iter__

```python
Header.__iter__() -> Iterator[str]
```

Iterate valued keyword names in card order.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L251)

<a id="py-zigfitsio-header-len"></a>
#### Header.__len__

```python
Header.__len__() -> int
```

Return the number of valued (non-commentary) keyword cards.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L258)

<a id="py-zigfitsio-header-keys"></a>
#### Header.keys

```python
Header.keys()
```

Return valued keyword names in card order.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L263)

<a id="py-zigfitsio-header-items"></a>
#### Header.items

```python
Header.items()
```

Return ``(keyword, value)`` pairs in card order.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L268)

<a id="py-zigfitsio-header-values"></a>
#### Header.values

```python
Header.values()
```

Return valued keyword values in card order.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L273)

<a id="py-zigfitsio-header-comment-of"></a>
#### Header.comment_of

```python
Header.comment_of(key: str) -> str
```

Return the comment belonging to ``key``, or an empty string.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L278)

<a id="py-zigfitsio-header-cards"></a>
#### Header.cards

```python
Header.cards() -> list[tuple[str, Any, str]]
```

Return materialized logical entries as ``(keyword, value, comment)`` tuples.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L284)

<a id="py-zigfitsio-header-comments"></a>
#### Header.comments

```python
Header.comments: list[str]
```

COMMENT card text (in order).

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L290)

<a id="py-zigfitsio-header-history"></a>
#### Header.history

```python
Header.history: list[str]
```

HISTORY card text (in order).

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L295)

<a id="py-zigfitsio-header-repr"></a>
#### Header.__repr__

```python
Header.__repr__() -> str
```

Render the header as human-readable FITS-style card rows.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/header.py#L299)

<a id="py-zigfitsio-finding"></a>
### Finding

```python
class Finding
Finding(severity, hdu, keyword, message)
```

One structural validation finding.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2088)

<a id="py-zigfitsio-finding-severity"></a>
#### Finding.severity

```python
Finding.severity
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2094)

<a id="py-zigfitsio-finding-hdu"></a>
#### Finding.hdu

```python
Finding.hdu
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2095)

<a id="py-zigfitsio-finding-keyword"></a>
#### Finding.keyword

```python
Finding.keyword
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2096)

<a id="py-zigfitsio-finding-message"></a>
#### Finding.message

```python
Finding.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2097)

<a id="py-zigfitsio-finding-repr"></a>
#### Finding.__repr__

```python
Finding.__repr__()
```

Return a compact diagnostic representation of this validation finding.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/core.py#L2099)

<a id="py-zigfitsio-fitserror"></a>
### FitsError

```python
class FitsError(Exception)
FitsError(status: int, message: str = '')
```

Base class for all errors from the FITS library. Carries the CFITSIO ``status`` code.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L267)

<a id="py-zigfitsio-fitserror-status"></a>
#### FitsError.status

```python
FitsError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L271)

<a id="py-zigfitsio-fitserror-message"></a>
#### FitsError.message

```python
FitsError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L272)

<a id="py-zigfitsio-fitsioerror"></a>
### FitsIOError

```python
class FitsIOError(FitsError)
FitsIOError(status: int, message: str = '')
```

An error while opening, reading, writing, or flushing FITS storage.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L276)

<a id="py-zigfitsio-fitsioerror-status"></a>
#### FitsIOError.status

```python
FitsIOError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L271)

<a id="py-zigfitsio-fitsioerror-message"></a>
#### FitsIOError.message

```python
FitsIOError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L272)

<a id="py-zigfitsio-fitsheadererror"></a>
### FitsHeaderError

```python
class FitsHeaderError(FitsError)
FitsHeaderError(status: int, message: str = '')
```

A FITS header or keyword is invalid.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L284)

<a id="py-zigfitsio-fitsheadererror-status"></a>
#### FitsHeaderError.status

```python
FitsHeaderError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L271)

<a id="py-zigfitsio-fitsheadererror-message"></a>
#### FitsHeaderError.message

```python
FitsHeaderError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L272)

<a id="py-zigfitsio-fitstableerror"></a>
### FitsTableError

```python
class FitsTableError(FitsError)
FitsTableError(status: int, message: str = '')
```

A FITS table operation or column definition is invalid.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L296)

<a id="py-zigfitsio-fitstableerror-status"></a>
#### FitsTableError.status

```python
FitsTableError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L271)

<a id="py-zigfitsio-fitstableerror-message"></a>
#### FitsTableError.message

```python
FitsTableError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L272)

<a id="py-zigfitsio-fitstypeerror"></a>
### FitsTypeError

```python
class FitsTypeError(FitsError, TypeError)
FitsTypeError(status: int, message: str = '')
```

A requested FITS or host-language datatype is unsupported.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L300)

<a id="py-zigfitsio-fitstypeerror-status"></a>
#### FitsTypeError.status

```python
FitsTypeError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L271)

<a id="py-zigfitsio-fitstypeerror-message"></a>
#### FitsTypeError.message

```python
FitsTypeError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L272)

<a id="py-zigfitsio-fitswcserror"></a>
### FitsWcsError

```python
class FitsWcsError(FitsError)
FitsWcsError(status: int, message: str = '')
```

A world-coordinate-system transform or definition is invalid.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L312)

<a id="py-zigfitsio-fitswcserror-status"></a>
#### FitsWcsError.status

```python
FitsWcsError.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L271)

<a id="py-zigfitsio-fitswcserror-message"></a>
#### FitsWcsError.message

```python
FitsWcsError.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L272)

<a id="py-zigfitsio-keywordnotfound"></a>
### KeywordNotFound

```python
class KeywordNotFound(FitsHeaderError, KeyError)
KeywordNotFound(status: int, message: str = '')
```

A header keyword does not exist (status 202). Also a ``KeyError`` for dict-like use.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L288)

<a id="py-zigfitsio-keywordnotfound-status"></a>
#### KeywordNotFound.status

```python
KeywordNotFound.status
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L271)

<a id="py-zigfitsio-keywordnotfound-message"></a>
#### KeywordNotFound.message

```python
KeywordNotFound.message
```

Public attribute.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L272)

<a id="py-zigfitsio-lowlevel"></a>
### lowlevel

```python
from zigfitsio import lowlevel
```

The explicitly supported ctypes namespace. See the [low-level reference](Python-API-Low-Level).

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/lowlevel.py#L1)

<a id="py-zigfitsio-version"></a>
### __version__

```python
__version__: str
```

The version string returned by the loaded native library.

[Source](https://github.com/anhydrous99/zigfitsio/blob/adb3d10bbf8f152634d91db99e66fa14b8cc149a/bindings/python/src/zigfitsio/__init__.py#L50)

---

Generated for v0.2.0 from `adb3d10bbf8f152634d91db99e66fa14b8cc149a`.
