Every build is checked against what fomod-installer's .NET build does with the same input.
The .NET build's behaviour is recorded once, on Windows, into `tests/reference/`, and each run
of the C++ build on Windows or Linux is compared with it. CI runs all three checks below on
both platforms.

## 1. Install runs: fomod-test

```
fomod-test --lib <ModInstaller.Native library> --data tests/data
           [--cases tests/cases] [--record <out.jsonl>] [--expect tests/reference/records.jsonl]
           [--filter <text>]
```

`fomod-test` loads the library at run time, so the same suite runs against this build and
against the .NET build. The build scripts run it with `--expect`.

What it runs:

1. **`test_supported`** cases: fomod-installer's `TestSupportDataSource`, plus extras.
2. **fomod-installer's own install tests**: `tests/data/Shared/{skyrim,fallout4,fomod-compliance}.json`
   against the real mod archives in `tests/data/Data/`, the set its `ModInstaller.Native.Tests`
   runs.
3. **`tests/cases/*`**: synthetic FOMODs for every schema version and the edge cases: ordering,
   conditions and their messages, presets, encodings, invalid and hostile scripts. Each case
   is a `case.json` plus an `archive/` folder. `variants` run the same archive with other
   settings: driving the dialog from another thread, a non-empty script path, a reversed file
   list, raw preset text.

The UI callbacks behave like fomod-installer's `ModInstallerWrapper` test helper. Every
install also checks `common_alloc_alive_count` before and after, so nothing leaks across the
C interface.

`--record` writes every callback and its payload, and every result, one JSON line per run.
`--expect` compares each run with the .NET build's record:

1. every host callback and its payload, in order, file reads included;
2. every log line, in any order (the completion is logged on another thread), without an
   exception's stack trace or buffer addresses;
3. the result, byte for byte;
4. errors, by their chain of exception types. The .NET build reports resource keys and stack
   traces, which this build can't reproduce.

A run missing from either side fails. On Linux, `\` and `/` are treated alike, because the
reference is recorded on Windows.

A case variant with a `deviation` field is one where this build differs on purpose (see
[[Compatibility]]). It isn't compared with the reference; its own expectations apply instead.

## 2. The C interface: fomod-abi-probe

```
pwsh scripts/run-abi-probes.ps1 [-Lib <library>]
```

Runs each probe in `tests/abi_probe.cpp` in its own process, so a crash in one doesn't hide
the rest, and compares the output with `tests/reference/abi-probes.txt`. The probes cover null
and malformed arguments, threading, stale callbacks, presets, regex translation and the
allocator. `tests/reference/abi-probes.deviations.txt` lists the lines expected where this
build differs on purpose, each with its reason.

## 3. The validator: check-validator

```
pwsh scripts/check-validator.ps1 [-Update]
```

Runs `fomod-tool validate` on every synthetic case and compares the reports with
`tests/reference/validator.txt`. This reference is this build's own output, reviewed by hand:
`-Update` rewrites it, and the diff is reviewed before it's committed.

## Re-recording the .NET reference

After adding or changing cases or probes, build fomod-installer's `src/ModInstaller.Native`
for win-x64 (Native AOT), then on Windows:

```
pwsh scripts/record-references.ps1 -Reference <path to the .NET ModInstaller.Native.dll>
```

This rewrites `tests/reference/records.jsonl` and `tests/reference/abi-probes.txt`. Review the
diff before committing it.
