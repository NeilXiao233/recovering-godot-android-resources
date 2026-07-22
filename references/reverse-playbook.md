# Reverse-Recovery Playbook

Use this reference for authorized Android/Godot resource recovery when the main workflow reaches container ambiguity, encrypted PCK entries, native key setup, or custom loaders. Commands are examples; preserve exact tool versions and adapt paths without overwriting evidence.

## Contents

1. Scope and evidence layout
2. Container and engine inventory
3. PCK and Sparse PCK handling
4. Proving transforms and keys
5. Godot encrypted-file notes
6. Recovering custom loaders
7. Test-first decoder pattern
8. Validation and reporting
9. Troubleshooting map

## 1. Scope and Evidence Layout

Before touching the archive, write a scope statement with one or more explicit denominators:

- **Packaged:** every matching resource physically present in the supplied containers.
- **Runtime-reachable:** packaged resources referenced by the shipped project, scenes, scripts, or catalogs.
- **Dependency-complete:** the requested roots plus every local dependency needed to parse or render them.
- **Generated:** resources created procedurally at runtime.
- **Server-delivered:** content fetched after installation and absent from supplied containers.

Do not merge these categories. “Recovered all packaged levels” may be provable while “recovered all game levels” is not.

Recommended evidence tree:

```text
case/
  source/       # immutable copies
  inventory/    # listings, manifests, hashes, versions
  extracted/    # lossless container extraction
  decoded/      # deterministic derived outputs
  tests/        # fixtures and parser/invariant checks
  logs/         # commands and tool output
  report/       # manifests and conclusions
```

Hash before extraction and again whenever an artifact crosses a transformation boundary:

```bash
shasum -a 256 "$INPUT"
zipinfo -1 "$INPUT" > inventory/container-entries.txt
unzip -t "$INPUT" | tee logs/archive-test.txt
```

Record `uname -a` and version output for the tools actually used. Keep source files read-only and do all transformations in derived directories.

## 2. Container and Engine Inventory

### XAPK and split APKs

An XAPK is usually a ZIP containing a base APK, configuration splits, and sometimes Play Asset Delivery APKs. Extract the outer container losslessly, then inventory every inner APK separately:

```bash
mkdir -p extracted/xapk
unzip -q "$INPUT" -d extracted/xapk
find extracted/xapk -type f -name '*.apk' -print | sort
find extracted/xapk -type f -name '*.apk' -exec shasum -a 256 {} \; > inventory/apk-sha256.txt
```

Useful inspection commands:

```bash
apksigner verify --verbose --print-certs base.apk
aapt2 dump badging base.apk
aapt2 dump xmltree base.apk AndroidManifest.xml
zipinfo -1 base.apk | sort
unzip -l base.apk | rg '(^|/)(assets|lib)/|project\.binary|\.pck$|sparsepck'
```

Build a split table containing filename, package/module name, split role, ABI, size, SHA-256, and relevant `assets/` entries. Do not assume the base APK owns the game data.

### Engine and ABI signals

Corroborate the engine/version from multiple sources:

- native libraries such as `libgodot_android.so` or renamed equivalents;
- `project.binary`, `.pck`, `assets.sparsepck`, `GDSC`, or `GDPC` signatures;
- symbols, strings, export metadata, Android components, and PCK headers;
- ABI directories under `lib/`.

Use JADX/Apktool for Java, manifest, resources, and glue code. Use `readelf`, `rz-bin`, Rizin/Cutter, Ghidra, IDA, or `objdump` for native code. Tool identification is evidence, not proof of a specific file format version.

## 3. PCK and Sparse PCK Handling

Start with a compatible GDRE Tools build and preserve its logs. Confirm the pack owner and operate on the directory shape expected by the tool, especially the correct APK `assets/` root.

### Sparse PCK compatibility fallback

Sparse PCK exports can split metadata and data across an asset-pack APK. A common failure mode is that a tool opens the project directory but feeds encrypted payload bytes to a plaintext parser.

When that happens:

1. Locate the APK that owns `assets.sparsepck` and its companion entries.
2. Extract that APK independently, preserving its internal relative paths.
3. Point the tool at the extracted project/assets root it expects, not the XAPK root.
4. Compare the tool's directory listing with `zipinfo` and the sparse metadata.
5. If directory enumeration succeeds but individual files fail, isolate one entry and trace its decrypt/decompress path.
6. Manually decode only after the key, mode, header, length, and integrity behavior are proven.
7. Feed decoded bytes to the native parser or a faithful parser and validate multiple independent entries.

Do not treat “GDRE cannot open it” as evidence that the pack is corrupt. Conversely, directory visibility does not prove that file payloads were decoded correctly.

## 4. Proving Transforms and Keys

Model each target as a transformation chain:

```text
container entry
  -> raw stored bytes
  -> optional container decompression
  -> optional encryption header parsing
  -> decrypt
  -> optional custom decode/decompress
  -> engine/resource parser
  -> domain invariants
```

Evidence strength, strongest first:

1. Matching engine or application source at the observed version.
2. Decompiler/disassembly data flow into the actual loader or key-setup function.
3. Runtime observation at the loader boundary.
4. Successful parsing plus native checksum/integrity validation across independent samples.
5. Plausible strings, entropy, filenames, or one visually convincing output.

Items 4-5 alone should not establish key provenance. In an authorized recovery or defensive assessment, extracting the actual key is allowed when its setup/derivation or controlled decrypt boundary is proven. A key candidate must be shown reaching key setup and should validate at least two independent encrypted artifacts or a directory-integrity mechanism. Keep recovered secrets local and redact them from public reports and repositories.

### ARM64 static tracing

Search native strings and references around PCK, encryption, parse errors, and key setup:

```bash
rz-bin -I lib/arm64-v8a/libtarget.so
rz-bin -zz lib/arm64-v8a/libtarget.so | rg -i 'pck|encrypt|decrypt|key|checksum|parse'
readelf -lW lib/arm64-v8a/libtarget.so
readelf -rW lib/arm64-v8a/libtarget.so
```

For ARM64, constants are often addressed through `ADRP` plus `ADD`/`LDR`, possibly via a GOT relocation. Follow register data flow into the call that initializes the pack or encrypted-file access. Convert a virtual address to a file offset only through the containing load segment:

```text
file_offset = segment_file_offset + (virtual_address - segment_virtual_address)
```

Verify segment membership and endianness before reading bytes. A printable 32-byte sequence near “key” text is not a confirmed AES key.

### Runtime escalation

Use Frida, LLDB, or engine logging only when static analysis leaves a named unresolved edge, for example an obfuscated runtime-derived key or transform assembled across JNI calls. Hook the narrowest stable boundary: the key-setup call, decrypt input/output, or parser input. Record module build identity, offsets/symbols, buffer length, hashes, and reproduction steps. Avoid broad memory dumping.

## 5. Godot Encrypted-File Notes

Godot formats vary by major/minor version, export options, and custom forks. Always identify the closest matching engine source tag and verify the implementation before writing a decoder.

In relevant Godot 4.x implementations, a standard encrypted-file stream may contain:

```text
[optional engine-defined magic]
[16-byte MD5 of plaintext]
[little-endian uint64 plaintext length]
[16-byte IV]
[AES-256-CFB ciphertext padded to a 16-byte boundary]
```

This layout is a hypothesis until confirmed against the matching source and target bytes. Check whether magic is enabled, how the key is supplied, how padding is handled, whether the MD5 is plaintext integrity, and whether a custom build changed any step. Do not substitute AES-CBC, CTR, ECB, or ad hoc padding because a library default makes the sample look plausible.

Validation must include the stored length, integrity digest when present, parser acceptance, and multiple files. Output bytes beginning with a familiar signature are useful evidence but not sufficient proof.

## 6. Recovering Custom Loaders

Level/config files may use ordinary extensions while carrying encoded, compressed, encrypted, or binary data. Locate every loader and export-time writer that touches the target path.

Inspect:

- decompiled GDScript (`GDSC`/`GDPC`) and script constants;
- calls involving `FileAccess`, `JSON`, `Marshalls`, `PackedByteArray`, compression, XOR, base64, and encryption;
- path construction, suffix selection, resource remapping, and export plugins;
- native or Java/JNI helpers called by the script;
- the reverse transform used by editor/export tooling, if packaged.

Write down the exact ordered transform, including byte/text boundaries and encodings. For example:

```text
read bytes -> remove verified prefix -> decrypt -> decompress -> UTF-8 -> JSON parse
```

Never infer this order from an extension or try permutations until one stops throwing. If semantic field names are stripped, preserve unknown fields and report their meaning as inferred until game code or invariants confirm them.

## 7. Test-First Decoder Pattern

Create a minimal fixture from one immutable packaged artifact and state the expected invariant before implementing the decoder.

```python
def test_decodes_known_level_with_valid_shape():
    raw = fixture_bytes("level_sample.bin")
    decoded = decode_level(raw)
    assert decoded["width"] > 0
    assert decoded["height"] > 0
    assert len(decoded["cells"]) == decoded["width"] * decoded["height"]
```

Run it before `decode_level` exists or before the transform is implemented. Confirm it fails for the expected missing behavior, not a broken fixture. Then implement only the transform proven by the loading path and rerun.

Before batch decoding, add failure tests for at least:

- wrong key or integrity mismatch;
- truncation and impossible stored length;
- malformed compression or text encoding;
- parser/schema rejection;
- accidental overwrite or output-name collision.

Make the batch command deterministic and idempotent. Emit a manifest with source path/hash, transform version, output path/hash, parser result, and status. One successful sample is a decoder proof-of-concept, not completeness.

## 8. Validation and Reporting

Use at least three layers where applicable:

### Byte and container validation

- source/output SHA-256;
- stored length and digest/checksum;
- unique mapping from input entry to output;
- archive/PCK entry count reconciliation.

### Parser validation

- Godot/resource parser acceptance;
- JSON/binary schema acceptance;
- referenced resources resolve within the declared scope;
- no silent fallback to plaintext or placeholder data.

### Domain validation

- expected level numbering/ranges and no duplicates;
- grid dimensions, cell counts, coordinates, IDs, and reference bounds;
- cross-file catalogs and dependencies agree;
- representative early, middle, late, and structurally unusual samples pass.

Maintain a status manifest such as:

| Status | Meaning |
|---|---|
| confirmed | Transform and parser/invariants are independently supported |
| inferred | Plausible interpretation with incomplete semantic evidence |
| unresolved | Packaged candidate exists but its chain is not closed |
| generated | Created at runtime rather than stored as a recoverable artifact |
| server-delivered | Referenced or observed but absent from supplied packages |

The final report should state input hashes, tools/versions, denominator, recovered counts, failed counts, validation coverage, evidence for keys/transforms, unresolved gaps, and exact reproduction commands. Match completion language to the request: do not require full application reconstruction when the authorized goal is only packaged-resource recovery.

## 9. Troubleshooting Map

| Symptom | Likely issue | Next action |
|---|---|---|
| Base APK has little game data | Asset pack or split owns resources | Inventory every inner APK and split manifest |
| GDRE lists paths but parse fails | Sparse layout or encrypted bytes treated as plaintext | Extract owning pack, isolate one entry, prove decrypt path |
| Candidate key decrypts one file | False positive or incomplete framing | Prove key setup data flow; validate digest and multiple files |
| Output starts like JSON but parser fails | Wrong length, encoding, transform order, or partial plaintext | Recheck loader and stored metadata; do not repair bytes by hand |
| Some numbered levels are absent | Denominator mismatch, generation, or remote delivery | Trace catalogs and report categories separately |
| Runtime hook seems easiest | Static chain has not been exhausted | Name the missing edge and try source/decompiler/data-flow evidence first |
| Batch produces many files quickly | Validation is too weak | Stop, test one artifact red-green, then add manifest and invariants |

### Generic worked path

Given an authorized XAPK containing `base.apk`, an ABI split, and an asset-pack APK:

1. Hash and list the outer archive and every APK.
2. Show that the asset-pack APK owns the sparse PCK and preserve its `assets/` layout.
3. Use the project metadata to enumerate candidate level entries.
4. Trace the engine's encrypted-file setup and the project's custom level loader.
5. Make one packaged level fail the intended parser/invariant test.
6. Implement the proven decrypt/decode chain and make that test pass.
7. Batch only the enumerated packaged set and produce a per-entry manifest.
8. Reconcile recovered outputs against the packaged denominator; list runtime-generated or remote content separately.
