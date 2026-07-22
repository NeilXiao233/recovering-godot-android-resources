---
name: recovering-godot-android-resources
description: Use when recovering level, configuration, script, media, or other packaged resources from an authorized Godot Android APK, XAPK, split APK, asset pack, PCK, or Sparse PCK after source assets are unavailable.
---

# Recovering Godot Android Resources

## Overview

Recover resources through a reproducible evidence chain. Do not overstate completeness.

## Purpose and Authorization

This skill covers (1) recovering data and resources from an owned or authorized Godot Android package when source assets are lost, and (2) authorized offline assessment of your own test builds, including key recovery to test hardening. At task start, state ownership, artifacts, goal, approved scope, and exclusions. Key recovery is in scope when authorized: trace or capture the actual key at setup/decrypt boundaries and validate it; do not invent candidates or publish recovered secrets. Exclude third-party apps, services, accounts, credentials, and unrelated data.

## Required Workflow

1. **Define the target.** State whether “all” means packaged, runtime-reachable, dependency-complete, generated, or server-delivered resources. Set expected counts, ranges, or dependency closure.
2. **Freeze evidence.** Copy inputs read-only; record SHA-256 hashes, split relationships, tool versions, and transformations. Never modify the sole source artifact.
3. **Inventory first.** Identify splits, asset packs, ABI, Godot version signals, `project.binary`, PCK/Sparse PCK layout, native libraries, scripts, and loaders.
4. **Trace the load path.** Extensions are labels only. Derive format and transform order from matching engine source, decompiled code, native data flow, headers, checksums, and parser behavior.
5. **Prefer static recovery.** Use Frida, LLDB, or runtime capture only when static evidence cannot close a named gap. Capture the smallest useful boundary.
6. **Decode test-first.** Make one artifact fail a parser or invariant test. Implement only the proven transform, pass the test, then batch. Never invent keys, cipher modes, compression, or semantics; authorized key recovery remains in scope when its data flow and validation are proven.
7. **Validate the denominator.** Check counts, numbering, hashes, uniqueness, dependencies, constraints, and multiple artifacts. Confirm a PCK key only when it reaches key setup and validates independent files or directory checksums.
8. **Report boundaries.** Separate confirmed, inferred, unresolved, generated, and server-delivered resources. Retain commands, manifests, hashes, and tests.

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
