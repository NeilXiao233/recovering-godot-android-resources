---
name: recovering-godot-android-resources
description: Use when recovering level, configuration, script, media, or other packaged resources from an authorized Godot Android APK, XAPK, split APK, asset pack, PCK, or Sparse PCK after source assets are unavailable.
---

# Recovering Godot Android Resources

## Overview

Recover resources through a reproducible evidence chain: `container entry -> bytes -> transforms -> parser -> validated object`. Never claim more completeness than the measured denominator supports.

Only inspect authorized software. Preserve originals and do not access unrelated data or services.

## Required Workflow

1. **Define the target.** State whether “all” means packaged, runtime-reachable, dependency-complete, generated, or server-delivered resources. Set expected counts, ranges, or dependency closure.
2. **Freeze evidence.** Copy inputs read-only; record SHA-256 hashes, split relationships, tool versions, and transformations. Never modify the sole source artifact.
3. **Inventory first.** Identify splits, asset packs, ABI, Godot version signals, `project.binary`, PCK/Sparse PCK layout, native libraries, scripts, and loaders.
4. **Trace the load path.** Extensions are labels only. Derive format and transform order from matching engine source, decompiled code, native data flow, headers, checksums, and parser behavior.
5. **Prefer static recovery.** Use Frida, LLDB, or runtime capture only when static evidence cannot close a named gap. Capture the smallest useful boundary.
6. **Decode test-first.** Make one known artifact fail a parser or invariant test. Implement only the proven transform, pass the test, then batch. Never guess keys, cipher modes, compression, or semantics.
7. **Validate the denominator.** Check counts, numbering, hashes, uniqueness, dependencies, constraints, and multiple artifacts. Confirm a PCK key only when it reaches key setup and validates independent files or directory checksums.
8. **Report boundaries.** Separate confirmed, inferred, unresolved, generated, and server-delivered resources. Retain commands, manifests, hashes, tests, and failures.

Read [references/reverse-playbook.md](references/reverse-playbook.md) before handling encrypted entries, Sparse PCK incompatibilities, native key tracing, or custom payloads.

## Quick Reference

| Situation | Required response |
|---|---|
| GDRE rejects a Sparse PCK | Extract the owning asset-pack APK, use its correct `assets/` root, then isolate and verify encrypted entries |
| Filename says JSON/image | Inspect magic and loader code; do not trust the extension |
| Candidate key appears in a binary | Prove its path into key setup and validate more than one artifact |
| Custom level transform exists | Decompile the loader, write one failing fixture, then implement and batch |
| Some levels are missing | Reconcile against the declared denominator; do not label runtime/generated content as packaged |

## Stop Conditions

Stop and report the gap when authorization is unclear, content is remote-only, a transform remains unproven, validation fails, or runtime work exceeds scope. Never turn uncertainty into a guessed decoder or “complete” claim.

## Compact Example

For an XAPK with a base APK and asset-pack APK: hash both, inventory splits, locate the PCK owner, extract from the asset pack, trace one level through its loader, prove its transform with a failing-then-passing parser test, batch the numbered set, and report recovered count versus the packaged denominator.
