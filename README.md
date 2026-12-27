# C / Systems Experiments

A small archive of low-level C/CMake experiments created while exploring simulation, numerical code and native build tooling.

## Contents

- `cevolution/` — evolutionary / simulation experiments
- `clife/` — an early Game of Life implementation; the actively developed successor lives in the dedicated [`clife`](https://github.com/lisu188/clife) repository
- `cneuro/` — neural/network-oriented C experiments
- `cmake/` — shared CMake helpers and build experiments

## Build

Use CMake 4.0.2 or newer, a C++26 compiler such as GCC 15 or Clang 20, and Boost.Filesystem.
The vstd submodule supplies the `vstd::headers` target and checks compiler support.

```bash
git submodule update --init --recursive
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target cneuro clife
./build/cneuro/cneuro
```

To use a sibling checkout, configure with `-DVSTD_SOURCE_DIR=../vstd` from the repository root.

The archived `cevolution.cpp` contains Java syntax and does not use vstd. Build the targets above individually until that source is ported to C++.

## Status

**Legacy experiment collection.** This repository is intentionally an engineering notebook rather than a maintained product. It remains public to show earlier native-code exploration; current systems/performance work is better represented by `clife`, `fall-of-nouraajd`, `clash-disassembly` and `clash-hd`.
