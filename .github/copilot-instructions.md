# Copilot Instructions for rardecode

## Purpose

This repository is a Go library for reading and decoding RAR archives (not a CLI app). Prioritize correctness, stream safety, and backward compatibility across supported RAR versions.

## Quick Start Commands

Run these from the repository root:

- `go test ./...` (primary validation; currently also acts as compile check)
- `go vet ./...` (optional static checks)
- `gofmt -w <changed-files>` (format only files you modify)

Notes:

- The module target is Go (see go.mod for version).
- There are currently no `*_test.go` files, so `go test ./...` reports `[no test files]` while still validating package buildability.

## Repository Map

Core files and boundaries:

- `reader.go`: public API (`Reader`, `ReadCloser`, `FileHeader`) and archive file traversal behavior.
- `archive.go`: shared archive constants, errors, block/header primitives.
- `archive15.go`: RAR 1.5 style archive block parsing.
- `archive50.go`: RAR5 archive block parsing.
- `decode_reader.go`: decode orchestration and sliding window management; selects decoder implementation.
- `decode20.go`, `decode29.go`, `decode50.go`: decoder implementations for specific RAR generations.
- `decode20_lz.go`, `decode20_audio.go`, `decode29_lz.go`, `decode29_ppm.go`: algorithm-specific decode logic.
- `filters.go`, `vm.go`: filter pipeline and VM-related transform support.
- `bit_reader.go`, `huffman.go`, `bufio.go`: low-level bitstream, huffman, and buffering primitives.
- `volume.go`, `fs.go`: volume and filesystem-facing integration.

## Project Conventions

Follow these patterns when editing:

- Keep exported API stability in mind. This is a reusable library package, so avoid breaking exported types or error behavior unless explicitly requested.
- Preserve error style: exported errors are package-level `Err...` vars with `rardecode:` prefix text.
- Prefer existing decode abstractions over ad hoc logic:
  - Decoder selection and lifecycle belong in `decode_reader.go`.
  - Format-specific header parsing belongs in `archive15.go` or `archive50.go`.
- Maintain streaming semantics:
  - Avoid reading entire files into memory when existing reader/window patterns can be used.
  - Keep `io.Reader`/`io.WriterTo` behavior consistent.
- Keep integer and offset handling conservative:
  - Most sizes/offsets are `int64` at interfaces and file metadata boundaries.
  - Decode window/index math is performance-sensitive; avoid unnecessary allocations.
- Match current style:
  - Minimal dependencies from Go stdlib.
  - Small focused helpers.
  - Comments mainly on exported types/functions and non-obvious decode logic.

## Validation Checklist for Changes

After code edits, run:

- `go test ./...`
- `go vet ./...` when touching decode/header parsing logic or public APIs

If you modify behavior in one decoder variant, review cross-version impact in:

- `decode_reader.go`
- `archive.go`
- matching version file (`decode20.go`, `decode29.go`, `decode50.go`)

## Common Pitfalls

- Mixing decoder versions within one archive is intentionally restricted (`ErrMultipleDecoders`), so be careful when changing decoder initialization flow.
- Solid archive behavior and filter queues are stateful; resets must remain correct across file boundaries.
- This repository has minimal docs/tests, so use nearby files as source-of-truth examples instead of inventing new patterns.

## Reference Docs

- Project overview: `README.md`
- Module/version baseline: `go.mod`
