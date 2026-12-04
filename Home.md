xqe-fomod-tool is a C++ FOMOD installer and FOMOD validation toolkit, built from the scripting
source of Vortex's [fomod-installer](https://github.com/Nexus-Mods/fomod-installer). It runs on
64-bit Windows and on 64-bit Linux with glibc 2.38 or newer (Ubuntu 24.04 and later, current
Arch). Nothing else needs to be installed.

## What's in a release

| file | what |
|---|---|
| `fomod-tool` (`.exe` on Windows) | Checks a FOMOD the way an install sees it, lints its XML and pretty-prints it. See [[fomod-tool]]. |
| `ModInstaller.Native.dll` + `.lib` / `ModInstaller.Native.so` | A C++20 reimplementation of fomod-installer's Native AOT library. Same file name, same C interface, same results. See [[C ABI]]. |
| `ModInstaller.Native.h`, `FomodValidator.h` | The headers. |
| `README.md`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, `LICENSES/` | The licenses of the project and of every library linked into it. |

Downloads are on the [releases page](https://github.com/cecell/xqe-fomod-tool/releases), one
zip per platform, with `SHA256SUMS.txt`.

## Pages

1. [[fomod-tool]]: commands, options, exit codes and every diagnostic code.
2. [[C ABI]]: the library's functions, the memory contract and `validate_fomod`.
3. [[Compatibility]]: how closely the library matches the .NET build, and where it differs.
4. [[Building]]: toolchain, dependencies, build scripts and checks.
5. [[Testing]]: the test suite and how it's compared with the .NET build.
6. [[Releasing]]: how a release is built, checked and published.
7. [[Provenance]]: which upstream files each part comes from, and how to refresh them.

## License

GPL-3.0, like the fomod-installer code it's derived from.
