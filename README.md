# Schnitzel sources mirror

Copies of the source archives and tools that [Schnitzel](https://github.com/Tennessene/schnitzel)'s
Wine engine build uses, kept so the engine can still be rebuilt if an original download
disappears or changes.

- Every file is in the release [`sources`](https://github.com/Tennessene/schnitzel-sources/releases/tag/sources),
  byte for byte identical to the file pinned in `engines/inputs.json` in the
  [Schnitzel repository](https://github.com/Tennessene/schnitzel) (name, size and SHA-256). Files pinned elsewhere in Schnitzel's `engines/` folder are kept here
  the same way.
- Schnitzel's build downloads each file from its original source first and falls back to this
  mirror; either way the SHA-256 must match the pin, so this mirror can't change what is built.
- The `moltenvk-*.bundle` files are the exception: they exist only here. Each is a Git bundle
  with one commit of a public repository that MoltenVK's build uses; `engines/moltenvk-deps.json`
  in the Schnitzel repository says which repository and commit. The commit ID shows that the
  contents are the original's.
- Each file keeps its own license, as published by its authors (listed per file in
  `inputs.json`). Nothing here is Schnitzel's own work, and nothing here is closed source:
  never Apple's D3DMetal, never any closed part of CrossOver.
- To check a file: `shasum -a 256 <file>` and compare with its `sha256` in `inputs.json`.
  GitHub also shows each release file's SHA-256.

This repository holds no code. Changes come only from Schnitzel's maintainers, when a pin
in Schnitzel changes.
