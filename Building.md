## Toolchain

| | Windows x64 | Linux x64 |
|---|---|---|
| compiler | MSVC 14.44 (v143 toolset) | GCC 13 on Ubuntu 24.04 (WSL works) |
| vcpkg triplet | `x64-windows-static`: static CRT, so the DLL needs no runtime | `x64-linux`: static libraries; libstdc++ and libgcc are linked statically |
| generator | Ninja | Ninja |
| CMake | 3.25 or newer | 3.25 or newer |

Release builds use exactly these compilers. The Windows build script refuses any toolset
other than 14.44, and the Linux script prints the GCC version it used.

## Dependencies

All dependencies come from vcpkg in manifest mode (`vcpkg.json`), at the manifest's
`builtin-baseline`. System libraries are never used.

1. libxml2: XML parsing and XSD validation.
2. PCRE2 (16-bit): regular expressions.
3. nlohmann-json.
4. libarchive, only for the `tools` feature: `fomod-tool` and the test runner read archives
   with it.

`VCPKG_ROOT` must point at a vcpkg checkout that contains the baseline commit.

Building needs no Node.js, .NET or Python. The .NET SDK is only used by the developer tools
that regenerate tables and test references (see [[Testing]] and [[Provenance]]).

## Build scripts

```
scripts\build-windows.cmd [--no-test]
scripts/build-linux.sh [--no-test]
```

Each script configures with its preset in `CMakePresets.json`, builds, and runs the test
suite against the .NET reference records (see [[Testing]]). `--no-test` skips the tests.

1. **Windows** finds Visual Studio with vswhere (`VSDIR` picks one) and loads the 14.44
   toolset. Output goes to `build/windows-release/`.
2. **Linux** builds in `~/build/xqe-fomod-tool/linux-release` (override with
   `FOMOD_LINUX_BUILD_DIR`), because a Linux file system is much faster than a mounted Windows
   drive. It then copies the binaries to `build/linux-release/`. Under WSL, run it through a
   login shell so `VCPKG_ROOT` is set: `bash -lc 'scripts/build-linux.sh'`.

## Outputs

| file | what |
|---|---|
| `ModInstaller.Native.dll` + `.lib`, or `ModInstaller.Native.so` | the installer library |
| `fomod-tool` (`.exe`) | validator, linter and formatter |
| `fomod-test` (`.exe`) | test runner (not shipped) |
| `fomod-abi-probe` (`.exe`) | C interface probes (not shipped) |

`src/exports.txt` fixes the exports: a `.def` file on Windows, a version script on Linux.
Nothing else leaks out of the library.

The version comes from one place, `project(xqe_fomod_tool VERSION ...)` in `CMakeLists.txt`.
The DLL's version resource and `fomod-tool --version` are generated from it.

## Checks on the binaries

```
pwsh scripts/check-binaries.ps1      # Windows
scripts/check-binaries.sh            # Linux
```

Both fail unless:

1. the library exports exactly the names in `src/exports.txt`;
2. the library and `fomod-tool` need nothing beyond the operating system: Windows system DLLs
   only (static CRT), or on Linux only glibc.

The Linux check also prints the newest glibc symbol used, which is the oldest glibc the
binaries run on: 2.38 for builds on Ubuntu 24.04.

## CI

`.github/workflows/build.yml` runs on every push to `main` and every pull request, with a
Windows job (`windows-2025`, MSVC 14.44) and a Linux job (`ubuntu-24.04`, GCC 13). Each job:

1. builds with vcpkg at the manifest's baseline, keeping a binary cache between runs;
2. runs the test suite, the C interface probes and the validator check (see [[Testing]]);
3. runs the binary checks and a `fomod-tool` smoke test;
4. keeps the binaries as artifacts.

Releases are built by a separate workflow; see [[Releasing]].
