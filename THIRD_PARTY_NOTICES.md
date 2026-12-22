# Third-party notices

BUAA CO Toolkit's own source code is licensed under the [MIT License](LICENSE).
That license does not apply to the bundled Icarus Verilog runtime or to other
third-party components; those components remain under their respective
licenses.

## Bundled Icarus Verilog 13.0 runtime

The extension bundles an Icarus Verilog 13.0 runtime for the current target
platform and runs it as a separate compiler/simulator process. Icarus Verilog
is free software licensed under `GPL-2.0-or-later` except where otherwise
stated upstream; the upstream distribution also includes `LGPL-2.1-or-later`
components. The GPL-covered binaries are redistributed under GPL version 3, as
permitted by their original license terms. The LGPL-covered components remain
under LGPL-2.1-or-later.

License texts are included in the VSIX at
[vendor/iverilog/GPL-3.0.txt](vendor/iverilog/GPL-3.0.txt),
[vendor/iverilog/LGPL-2.1.txt](vendor/iverilog/LGPL-2.1.txt), and each
runtime's `licenses/` directory.

Per-platform provenance, copyright, license and source details:

- [Windows x64](vendor/iverilog/win32-x64/THIRD_PARTY_NOTICES.md)
- [macOS Apple Silicon](vendor/iverilog/darwin-arm64/THIRD_PARTY_NOTICES.md)
- [macOS Intel](vendor/iverilog/darwin-x64/THIRD_PARTY_NOTICES.md)
- [Linux x64](vendor/iverilog/linux-x64/THIRD_PARTY_NOTICES.md)
- [Linux ARM64](vendor/iverilog/linux-arm64/THIRD_PARTY_NOTICES.md)

### Corresponding source

The [v1.6.4 GitHub Release](https://github.com/stone926/BUAA-CO-Toolkit/releases/tag/v1.6.4)
provides the corresponding source alongside the VSIX. Its source assets are the
eight archives named in the per-platform `CORRESPONDING_SOURCES.json`
(`v13_0.tar.gz` and the seven MSYS2 `*.src.tar.zst` packages), the checksum
file `SHA256SUMS`, and `buaa-co-toolkit-1.6.4-source.tar.gz`, a snapshot of the
tagged BUAA CO Toolkit repository containing the extension-side build and
patch scripts (including `vendor/iverilog/build-linux.sh`, the UTF-8 manifest
patch script and its manifest). For other releases, use the GitHub Release
whose tag equals the extension version.

## Bundled JavaScript dependencies

Third-party JavaScript dependency licenses are collected in
[out/THIRD_PARTY_NOTICES.md](out/THIRD_PARTY_NOTICES.md).
