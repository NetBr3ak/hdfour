# hdfour

hdfour reads HDF4 and HDF-EOS2 files, used for some NASA satellite data, without
the HDF4 C library. It is written in Rust, with Python and WebAssembly bindings.

Status: work in progress. Version 0.1.0 is on
[GitHub Releases](https://github.com/NetBr3ak/hdfour/releases), not on crates.io,
PyPI or npm.

The goal is to return every value of every dataset in [scope](#scope) bit-exactly as
the HDF4 C library's `SDreaddata` returns it, or an error that names the unsupported
feature. Today the [tests](#tests) check this on 21 generated files and on two files from
the HDF4 test suite that hold only unsupported data.

The reader is read-only. It returns raw stored values: it does not apply scale
or offset and does not mask fill values. Data that was never written reads as
the fill value.

![The browser inspector lists three datasets of a MODIS file and draws the vegetation index as a grey image](docs/inspector.png)

The [browser inspector](demo/README.md) with the vegetation index (NDVI) from the
MODIS product MOD13A2, processed by [NASA LP DAAC](https://doi.org/10.5067/MODIS/MOD13A2.006). The file stays in the browser.

## Install

### Python

You need Python 3.10 or later. The release has wheels for macOS 11 or later on
ARM64 and for Linux on x86-64 with glibc 2.34 or later.

```sh
# macOS on ARM64
python -m pip install https://github.com/NetBr3ak/hdfour/releases/download/v0.1.0/hdfour-0.1.0-cp310-abi3-macosx_11_0_arm64.whl

# Linux on x86-64
python -m pip install https://github.com/NetBr3ak/hdfour/releases/download/v0.1.0/hdfour-0.1.0-cp310-abi3-manylinux_2_34_x86_64.whl
```

On other systems, install Rust 1.85 or later and run `python -m pip install .` in
a clone of this repository.

### Rust

You need Rust 1.85 or later. Add the core crate from GitHub:

```sh
cargo add hdfour --git https://github.com/NetBr3ak/hdfour.git --tag v0.1.0
```

The `parallel` feature is on by default. It reads the chunks of one dataset on
several threads. The WebAssembly binding turns it off.

### JavaScript

The package is built for browsers and meant for use with a bundler. In Node.js, pass
the bytes of `hdfour_wasm_bg.wasm` to `init`, as [demo/smoke.mjs](demo/smoke.mjs) does.

```sh
npm install --allow-remote=root https://github.com/NetBr3ak/hdfour/releases/download/v0.1.0/hdfour-0.1.0.tgz
```

npm 12 refuses packages from an address without `--allow-remote=root`.

To build the module from source, you need the `wasm32-unknown-unknown` Rust target
and `wasm-bindgen-cli` 0.2.130. Run `sh demo/build.sh` in the repository root. It
writes the module and its JavaScript glue to `demo/pkg/`.

## Examples

The Python and Rust examples read [fixtures/F01.hdf](fixtures/F01.hdf), a small test
file from this repository.

### Python

```python
import hdfour

file = hdfour.open("fixtures/F01.hdf")
dataset = file["i16"]
print(dataset.shape)
print(dataset.read())  # NumPy array, C order, native byte order
```

Output:

```text
[3, 5]
[[-24867 -24604 -24341 -24078 -23815]
 [-23552 -23289 -23026 -22763 -22500]
 [-22237 -21974 -21711 -21448 -21185]]
```

To read two rows and three columns without requesting the whole array:

```python
tile = dataset.read_window(start=[1, 1], count=[2, 3])
assert tile.shape == (2, 3)
```

`start` counts from zero. `count` gives the number of values on each axis,
not the end position. This matches a unit-stride read with the HDF4 C library's
[`SDreaddata`](https://support.hdfgroup.org/releases/hdf4/documentation/HDF4_Reference_Manual.pdf#page=134).
Both lists must have one entry per dataset axis. A selection beyond an axis is
an error. A zero count returns an empty result, provided the other coordinates
are in range.
Plain arrays need only the selected bytes. Chunked arrays need the chunk table
and the chunks that overlap the selection. Linked storage and standalone
compressed streams may still need a full read. File limits still apply.

More in [docs/python.md](docs/python.md).

### Rust

```rust
fn main() -> hdfour::Result<()> {
    let file = hdfour::open("fixtures/F01.hdf")?;
    let dataset = file.dataset("i16")?;
    let array = file.read(dataset)?;
    println!("{} {:?}", dataset.name, array.shape); // i16 [3, 5]
    Ok(())
}
```

To print all metadata of a file, run
`cargo run -p hdfour --example ls -- fixtures/F01.hdf` in a clone. Examples and tests
in a clone need Rust 1.88 or later.
To read part of a dataset, use `file.read_window(dataset, &[1, 1], &[2, 3])?`.

`File::byte_len(dataset)` validates a dataset and returns its array size in bytes.
`File::read_into(dataset, output)` reads into an exact-length byte buffer in C order and native byte order.
Both methods require a dataset borrowed from the same open file. A clone or a
dataset from another file is rejected, even when its name is the same.

```rust
fn main() -> hdfour::Result<()> {
    let file = hdfour::open("fixtures/F01.hdf")?;
    let dataset = file.dataset("i16")?;
    let mut bytes = vec![0; file.byte_len(dataset)?];
    file.read_into(dataset, &mut bytes)?;
    Ok(())
}
```

`read_into` rejects a shorter or longer buffer. Use `byte_len` to apply the
file's limits before allocating; the byte buffer is not a typed Rust array.

### JavaScript

```js
import init, { File } from 'hdfour';

await init();
const file = File.fromBytes(bytes); // bytes: a Uint8Array with the file contents
try {
  const datasets = file.datasets();
  const values = file.read(0); // a typed array
} finally {
  file.free();
}
```

`file.readWindow(index, [1, 1], [2, 3])` returns part of a dataset as a flat typed
array in row order.

## Scope

The reader handles:

- the HDF4 header, data descriptor blocks and special elements;
- the SD layout with a `CDF0.0` Vgroup: datasets, dimensions (unlimited too),
  coordinate variables and attributes on the file, datasets and dimensions;
- the types i8, u8, i16, u16, i32, u32, f32, f64, char8 and uchar8, big-endian
  and little-endian;
- contiguous, linked and chunked storage;
- the codecs none, DEFLATE and RLE;
- datasets and chunks that were never written: they read as the fill value;
- HDF-EOS2 `StructMetadata`: grids and swaths, their fields linked to datasets,
  dimension maps and raw parameters.

Some features stop `read`. It returns an `Unsupported` error
with one of these feature names: `szip`, `nbit`, `skipping-huffman`, `jpeg`,
`imcomp`, `codec` (any other compression code), `external-element` and
`fill-type-mismatch`. A chunked dataset whose chunk table uses an unsupported
layout or type gives `vdata-interlace` or `number-type`.

Other features do not stop `open`. The reader leaves the object out and lists it
in `skipped()` with one of these names: `number-type`, `ragged-array`,
`vdata-interlace`, `legacy-sd-layout`, `eos-point`, `vdata-field`, `merged-field`
and `index-dimension-map`.

A file with a broken structure gives a `Malformed` error. So does an offset or
length past the end of the file or past 2^31 - 1. The parsing modules deny
indexing, unchecked arithmetic, `unwrap` and `panic` through Clippy lints.

There is no API for writing, raster images, annotations, Vdata tables or HDF5.
The reader does not compute projections or coordinates.

The table in [docs/format-coverage.md](docs/format-coverage.md) maps each feature
to the fixture that tests it.

## Resource limits

Every file is read under resource limits. A file over a limit gives a
`LimitExceeded` error. The Rust `Limits` defaults:

| Limit | Default |
|---|---|
| `max_descriptors` | 4,194,304 |
| `max_dd_blocks` | 65,536 |
| `max_group_depth` | 64 |
| `max_rank` | 32 |
| `max_array_bytes` | 2,147,483,648 (2 GiB) |
| `max_attribute_bytes` | 67,108,864 (64 MiB) |
| `max_metadata_bytes` | 67,108,864 (64 MiB) |
| `max_chunks` | 1,048,576 |
| `max_chunk_header_bytes` | 256 |

Rust code can set other limits with `File::from_source`. The browser binding uses
tighter limits: a file of at most 268,435,456 bytes (256 MiB), arrays of at most
256 MiB, attributes of at most 1 MiB and metadata of at most 16 MiB.

[docs/limits.md](docs/limits.md) explains what each limit bounds.

## Demo

The `demo/` folder holds a one-page browser inspector. It reads a file in the
browser, lists its datasets and previews a two-dimensional dataset in grey scale.
The page has no upload path.

1. Build the module: `sh demo/build.sh`.
2. Serve the repository root with any static HTTP server.
3. Open `/demo/` and pick an HDF4 file, or drop one on the page.

There is no public address for the demo. See [demo/README.md](demo/README.md).

## Benchmarks

The harness in `bench/` compares hdfour with pyhdf 0.11.7 and with GDAL built
with `libgdal-hdf4`. Speed comes from hyperfine: 3 warm-ups and 20 runs of one
read script per reader. Memory is the median peak RSS of 5 runs. Each reader must
first match the C library's golden bytes.

Measured by the author on 14 November 2026: revision `6a1a31e`, hdfour 0.1.0, pyhdf
0.11.7 (HDF4 4.2.15), GDAL 3.13.2, hyperfine 2.0.0, Python 3.12.16, Linux x86_64,
Intel Core i5-8350U, 16 GB of memory, an otherwise idle machine. Each time is the
median of 20 runs; each memory figure is the median peak RSS of 5 runs (GNU time,
KiB divided by 1024). `chunked.hdf` and `contiguous.hdf` were generated for this
benchmark; R01 is a real MODIS file.

| File | Reader | Median time | Median peak RSS |
|---|---|---:|---:|
| `chunked.hdf`: four 4800 by 4800 int16 datasets, DEFLATE-6 chunks | hdfour, one thread | 0.292 s | 73.2 MiB |
| | hdfour, all threads | 0.215 s | 75.2 MiB |
| | pyhdf | 0.322 s | 77.9 MiB |
| | GDAL | 0.462 s | 158.7 MiB |
| `contiguous.hdf`: one 8192 by 8192 float32 dataset | hdfour, one thread | 0.194 s | 284.5 MiB |
| | hdfour, all threads | 0.193 s | 284.8 MiB |
| | pyhdf | 0.246 s | 285.5 MiB |
| | GDAL | 0.407 s | 579.7 MiB |
| R01: a 282,525-byte MODIS file (see [corpus/README.md](corpus/README.md)) | hdfour, one thread | 0.097 s | 28.8 MiB |
| | hdfour, all threads | 0.096 s | 29.0 MiB |
| | pyhdf | 0.100 s | 29.6 MiB |
| | GDAL | 0.142 s | 67.5 MiB |

In this run hdfour reads both generated files in less time than pyhdf: the chunked
file in 9 percent less with one thread and 33 percent less with all threads, the
contiguous file in 21 percent less. On R01 the two are level. The `parallel`
feature shortened the chunked read by 26 percent. hdfour's peak memory is close to
pyhdf's and less than half of GDAL's.
These figures describe one machine and three files. The raw result file is not in
the repository. The method is in [bench/README.md](bench/README.md).

## Tests

`sh scripts/check.sh` runs `cargo fmt --check`, Clippy with warnings as errors,
`cargo test` for the workspace without the Python crate, `cargo doc` with
warnings as errors, and Ruff. It also checks that each parsing module still names
the `clippy::indexing_slicing` lint and that no crate has handwritten `unsafe`
code.

The Rust golden tests open the fixtures F01 to F21 and the committed corpus files
R02 and R03. They compare metadata, refusals and skipped objects with the
expected results, and every readable value with the C library's output, byte for
byte. A property test checks that random bytes never cause a panic.

The fixtures were written through the HDF4 C library 4.2.15 and HDF-EOS2 2.20
from conda-forge, by `fixtures/c/gen.c`. The golden values are the bytes that
`SDreaddata` returns (`fixtures/c/sdsdump.c`); the metadata comes from pyhdf
(`fixtures/dump.py`). `sh fixtures/build.sh` rebuilds them on Linux x86-64 from
a locked environment. See [fixtures/README.md](fixtures/README.md) and
[corpus/README.md](corpus/README.md).

Other tests:

- Python: `pip install pytest==9.2.0 pyhdf==0.11.7`, then
  `maturin develop && pytest -q python/tests`. This includes a comparison with
  pyhdf.
- WebAssembly: `node demo/smoke.mjs` after `sh demo/build.sh`.
- Fuzzing: four cargo-fuzz targets, `open_read_all`, `codec_deflate`,
  `codec_rle` and `odl`. They need the pinned nightly toolchain and cargo-fuzz.
  Run them with `sh fuzz/run.sh`. See [fuzz/README.md](fuzz/README.md).

## Credits

The format layouts follow the HDF4 C sources. R02 and R03 are test files from the
HDF4 source tree. [NOTICE](NOTICE) carries their licence. The reader depends on
the Rust crates miniz_oxide and bytemuck. The bindings use PyO3, rust-numpy,
wasm-bindgen and js-sys.

hdfour is an independent project. It is not affiliated with, endorsed by or supported
by The HDF Group or NASA. HDF is a trademark of The HDF Group.

## Licence

Licensed under either of [Apache License 2.0](LICENSE-APACHE) or
[MIT](LICENSE-MIT), at your option. See also [NOTICE](NOTICE).
