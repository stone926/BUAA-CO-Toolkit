# Third-party notices for the bundled linux-arm64 Icarus runtime

This directory contains the complete Icarus Verilog 13.0 installation prefix
built from the unmodified upstream v13_0 source archive on native linux-arm64
in an Ubuntu 22.04 container. It is distributed with BUAA CO Toolkit for the
extension's Verilog compiler and simulator integration. Icarus Verilog
remains under its upstream licenses; the repository's MIT license covers the
extension's own code and does not replace or restrict them.

BUAA CO Toolkit adds this notice and a copy of the upstream license text
under [licenses/](licenses/iverilog-COPYING.txt). The complete installed
prefix is retained, including targets, VPI modules, headers and documentation.

## Provenance and corresponding source

- Upstream: <https://github.com/steveicarus/iverilog>
- Version: Icarus Verilog 13.0, tag v13_0
- License: GPL-2.0-or-later AND LGPL-2.1-or-later
- Copyright: Copyright (c) 2000-2026 Stephen Williams (steve@icarus.com) and the
  Icarus Verilog contributors; the LGPL-2.1-or-later UDP primitives are
  Copyright (C) 2011-2016 Cary R. (cygcary@yahoo.com)
- License terms: [upstream COPYING (GPLv2)](licenses/iverilog-COPYING.txt),
  [GPL-3.0](../GPL-3.0.txt), and [LGPL-2.1](../LGPL-2.1.txt)
- Source URL: <https://github.com/steveicarus/iverilog/archive/refs/tags/v13_0.tar.gz>
- Source SHA-256: c897bbfa9848688982c6d5c30529fc29d68df0b9ff22ffa73bad89db73a7ce49
- Shared source manifest: [CORRESPONDING_SOURCES.json](../CORRESPONDING_SOURCES.json)
- Build recipe: [build-linux.sh](../build-linux.sh)
- Build environment: Ubuntu 22.04, native linux-arm64; GCC/G++, make, bison and flex
- C compiler: 11.4.0
- C++ compiler: 11.4.0

The source archive is also distributed with the extension's GitHub Release
attachments and its SHA-256 is recorded in the release's SHA256SUMS file.

## Licensing and GPLv3 redistribution

Icarus Verilog 13.0 includes components under `GPL-2.0-or-later` and
`LGPL-2.1-or-later` (upstream `tgt-vvp/COPYING.lesser`; the LGPL-2.1-or-later
parts include the UDP primitives emitted by `tgt-vlog95/logic_lpm.c`). The
GPL-covered binaries are redistributed under GPL version 3, as permitted by
their original license terms. The LGPL-covered components remain under
LGPL-2.1-or-later; their complete corresponding source is in the v13_0 source
archive.

The same GitHub Release also attaches a
`buaa-co-toolkit-<version>-source.tar.gz` snapshot of the tagged BUAA CO Toolkit
repository. It contains the extension-side build recipe
(`vendor/iverilog/build-linux.sh`), the shared license texts, and this notice
alongside the source archive.

## Build configuration

The build uses the upstream configure script without patches, with these
explicit environment variables and arguments:

```sh
CC=gcc CXX=g++ CFLAGS=-O2 CXXFLAGS=-O2 LDFLAGS= \
ac_cv_lib_termcap_tputs=no \
ac_cv_lib_readline_readline=no \
ac_cv_lib_readline_add_history=no \
ac_cv_lib_history_add_history=no \
ac_cv_lib_z_gzwrite=no \
ac_cv_lib_bz2_BZ2_bzdopen=no \
./configure --prefix=/opt/co-iverilog --libdir=/opt/co-iverilog/lib
make -j4
make DESTDIR="<temporary staging directory>" install
```

No native-CPU optimization or libvvp shared-library mode is enabled. The
runtime uses the host's standard glibc, libstdc++, libgcc and other system
libraries; these system libraries are not bundled. It does not require
Homebrew or use a private dynamic loader or LD_LIBRARY_PATH.

Optional termcap, readline, history, zlib and bzip2 library probes are
disabled. Verilog compilation, text output, readmemh and basic VCD output
remain available. FST/LXT/LXT2 compressed waveforms and readline line
editing are not provided.

The installation prefix is relocated by the extension, which invokes the
bundled compiler with -B pointing to this runtime's lib/ivl directory and
runs the bundled vvp explicitly.
