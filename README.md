# sor-reader

Zero-dependency TypeScript parser for **OTDR SOR files** (Standard OTDR Record, Bellcore/Telcordia SR-4731 v1.x and v2.x).

Works in **Node.js ≥ 18** and modern **browsers** (via Uint8Array — no Buffer required).

---

## Features

- Full SOR v1 and v2 support
- Parses all standard blocks: MapBlock, GenParams, SupParams, FxdParams, KeyEvents, DataPts, Cksum
- CRC16-CCITT checksum verification
- Trace data export as tab-separated `.dat` (identical to pyOTDR output)
- JSON output matching [pyOTDR](https://github.com/sid5432/pyOTDR) (sorted keys, 8-space indent)
- Browser-safe entry point (`sor-reader`) — no Node.js APIs in the core
- CLI tool for quick file processing
- Full TypeScript types and JSDoc

---

## Installation

```bash
npm install sor-reader
```

---

## Quick Start

### Node.js

```typescript
import { parseSorFile, toJSON, traceToString } from "sor-reader";

const result = await parseSorFile("measurement.sor");

console.log(`Format: v${result.format}`);
console.log(`Data points: ${result.FxdParams["num data points"]}`);
console.log(`Wavelength: ${result.FxdParams.wavelength}`);
console.log(`Checksum OK: ${result.Cksum.match}`);

// Write pyOTDR-compatible JSON
import { writeFileSync } from "fs";
writeFileSync("measurement-dump.json", toJSON(result));

// Write trace data
writeFileSync("measurement-trace.dat", traceToString(result.trace));
```

### Browser / Bundler

```typescript
import { parseSor, toJSON, traceToString } from "sor-reader";

// From a file input or fetch response
const response = await fetch("measurement.sor");
const buffer = await response.arrayBuffer();
const data = new Uint8Array(buffer);

const result = parseSor(data, "measurement.sor");
console.log(toJSON(result));
```

### CommonJS

```javascript
const { parseSorFile, toJSON } = require("sor-reader");
```

---

## CLI

```bash
# Parse a single file (writes measurement-dump.json + measurement-trace.dat)
npx sor-reader measurement.sor

# Multiple files
npx sor-reader *.sor

# Print JSON to stdout only
npx sor-reader --stdout --no-trace measurement.sor

# Skip JSON output
npx sor-reader --no-json measurement.sor
```

### CLI Options

| Option | Description |
|---|---|
| `--json` / `--no-json` | Write JSON dump (default: enabled) |
| `--trace` / `--no-trace` | Write trace `.dat` file (default: enabled) |
| `--stdout` | Print JSON to stdout instead of file |
| `--help`, `-h` | Show help |
| `--version`, `-v` | Print version |

---

## API Reference

### `parseSor(data, filename?, options?)`

Parse a SOR file from a `Uint8Array`.

```typescript
function parseSor(
  data: Uint8Array,
  filename?: string,
  options?: ParseOptions,
): SorResult
```

### `parseSorFile(filepath, options?)` _(Node.js only)_

Parse a SOR file from a filesystem path.

```typescript
async function parseSorFile(
  filepath: string,
  options?: ParseOptions,
): Promise<SorResult>
```

### `toJSON(result)`

Serialize a `SorResult` to a JSON string compatible with pyOTDR output (sorted keys, 8-space indent).

```typescript
function toJSON(result: SorResult): string
```

### `traceToString(trace)`

Convert trace data to a tab-separated string (`distance\tpower\n` per line).

```typescript
function traceToString(trace: TracePoint[]): string
```

---

## `SorResult` Structure

```typescript
interface SorResult {
  filename: string;
  format: 1 | 2;           // SOR version
  version: string;          // e.g. "2.00"
  mapblock: MapBlockInfo;
  blocks: Record<string, BlockInfo>;
  GenParams: GenParamsRaw;  // General parameters
  SupParams: SupParamsRaw;  // Supplier parameters
  FxdParams: FxdParamsRaw;  // Fixed parameters (wavelength, range, etc.)
  KeyEvents: KeyEventsRaw;  // Detected events and summary
  DataPts: DataPtsRaw;      // Trace metadata
  Cksum: CksumRaw;          // Checksum verification
  trace: TracePoint[];      // [{distance, power}, ...] in km / dB
}
```

### Key fields

| Field | Type | Description |
|---|---|---|
| `FxdParams["wavelength"]` | `string` | e.g. `"1310 nm"` |
| `FxdParams["num data points"]` | `number` | Number of trace samples |
| `FxdParams["range"]` | `number` | Measurement range in km |
| `FxdParams["resolution"]` | `number` | Sample resolution in m |
| `FxdParams["index"]` | `number` | Group index of refraction |
| `FxdParams["date/time"]` | `string` | Human-readable timestamp |
| `KeyEvents["num events"]` | `number` | Number of detected events |
| `Cksum.match` | `boolean` | Whether checksum is valid |
| `trace[i].distance` | `number` | Distance in km |
| `trace[i].power` | `number` | Signal level in dB |

---

## Compatibility

| Environment | Support |
|---|---|
| Node.js ≥ 18 | Full (including `parseSorFile`) |
| Node.js 16 | Core `parseSor` only (no `parseArgs` for CLI) |
| Browsers (modern) | `sor-reader` entry — all features except `parseSorFile` |
| Deno | Use `parseSor` with `Uint8Array` from `Deno.readFile` |
| Bun | Full support |

---

## Comparison with pyOTDR

| Feature | pyOTDR (Python) | sor-reader (TS) |
|---|---|---|
| SOR v1 | ✅ | ✅ |
| SOR v2 | ✅ | ✅ |
| CRC16 checksum | ✅ | ✅ |
| Trace output | ✅ | ✅ (byte-identical) |
| JSON output | ✅ | ✅ (byte-identical) |
| Browser support | ❌ | ✅ |
| TypeScript types | ❌ | ✅ |
| Zero dependencies | ❌ (crc pkg) | ✅ |
| CLI | ✅ | ✅ |

---

## SOR File Format

SOR files follow the Bellcore/Telcordia SR-4731 standard for OTDR (Optical Time-Domain Reflectometer) measurements. The format stores:

- **General parameters**: fiber type, cable ID, operator, location
- **Supplier parameters**: OTDR make/model, firmware version
- **Fixed parameters**: wavelength, pulse width, measurement range, IOR
- **Key events**: detected splices, reflections, and end-of-fiber
- **Data points**: raw backscatter trace samples
- **Checksum**: CRC16-CCITT over all preceding bytes

---

## Licensing and source provenance

The [npm registry metadata for `sor-reader@1.0.0`](https://registry.npmjs.org/sor-reader/1.0.0)
declares `MIT` and identifies the source as
[`eabdefec95a1ff00ee48ca8f4368a69b942d9fac`](https://github.com/ismaelvega/sor-reader/tree/eabdefec95a1ff00ee48ca8f4368a69b942d9fac).
The TypeScript embedded in the published source maps matches that revision, and
the published JavaScript and declaration files rebuild byte for byte from it.
The source revision and the [published archive](https://registry.npmjs.org/sor-reader/-/sor-reader-1.0.0.tgz)
both lack a standalone copyright and license notice.

The TypeScript parser runs without a pyOTDR dependency and was built to match
[pyOTDR](https://github.com/sid5432/pyOTDR) output. The release source explicitly
references the upstream implementation. For example, the
[`KeyEvents` decoder](https://github.com/ismaelvega/sor-reader/blob/eabdefec95a1ff00ee48ca8f4368a69b942d9fac/src/keyevents.ts)
follows the same event-labeling rules and uses the same diagnostic strings as
[pyOTDR's decoder](https://github.com/sid5432/pyOTDR/blob/b9bd1ae12ed34324e9e126bf85f8e102b41ce9ee/pyotdr/keyevents.py).
pyOTDR's [repository license](https://github.com/sid5432/pyOTDR/blob/b9bd1ae12ed34324e9e126bf85f8e102b41ce9ee/LICENSE)
contains the GPL version 3 text, and its [package metadata](https://pypi.org/project/pyotdr/2.1.1/)
identifies the license as GPL v3 or later.

The `.sor`, `.json`, and `.dat` fixtures for `demo_ab`, `M200_Sample_005_S13`,
and `sample1310_lowDR` in the 1.0.0 source revision match the nine corresponding
files in [pyOTDR's sample data](https://github.com/sid5432/pyOTDR/tree/b9bd1ae12ed34324e9e126bf85f8e102b41ce9ee/data)
byte for byte. The npm archive omits those fixtures.

The applicability of MIT to the released parser is unresolved. Confirming that
requires reviewing how the parser was written and what permissions apply to
third-party material, including the repository fixtures. The
[licensing inquiry](https://github.com/ismaelvega/sor-reader/issues/2) tracks
that work. npm's [publishing rules](https://docs.npmjs.com/cli/v11/commands/npm-publish/)
require a new version to ship an updated archive with the applicable notice.
