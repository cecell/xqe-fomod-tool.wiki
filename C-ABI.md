The library has a plain C interface. Any language that can load a shared library and pass
function pointers can use it, and there's no Node.js or .NET dependency at build time or at
run time.

`ModInstaller.Native.h` is the header that fomod-installer's .NET build generates with
BUTR.NativeAOT.Generator. This library implements every function in it with the same
behaviour, so a host written against that header works unchanged with either library.

| export | purpose |
|---|---|
| `common_alloc`, `common_dealloc`, `common_alloc_alive_count` | the shared allocator (see "Memory" below) |
| `set_file_system_callbacks`, `set_default_file_system_callbacks` | where script and archive files are read from |
| `set_logging_callbacks`, `set_default_logging_callbacks`, `dispose_default_logger`, `log_message` | logging |
| `create_handler`, `dispose_handler` | a handler holds the host's plugin, version and UI callbacks |
| `test_supported` | whether an archive can be installed, and which files are needed to decide |
| `install` | runs the install; the result arrives through a callback |
| `validate_fomod` | **not in the .NET build**: the validator (see below) |

The library exports exactly these names and nothing else.

## Conventions

1. Strings are UTF-16 (`char16_t`) and NUL-terminated. JSON parameters are UTF-16 JSON text.
2. Results are `return_value_*` structs: `error` (a string, or NULL) plus a value. Errors are
   .NET exception texts, starting with the exception type, for example
   `System.ArgumentNullException: ...`. Where the .NET build raises an exception, this library
   raises one of the same type.
3. `install` returns at once. The result is delivered through its callback from another
   thread, as the .NET build's `Task.ContinueWith` does. A cancelled install delivers a result
   with both `error` and `value` NULL.
4. The UI callbacks (`select`, `continue`, `cancel`) take the context pointer passed to
   `p_ui_start_dialog`. They may be called from any thread, and from inside
   `p_ui_update_state`. The library never holds a lock while it calls into the host, so a host
   that drives the dialog from its own UI thread doesn't deadlock.
5. Logging matches the .NET build's: the same scopes, in the same order, with the same text.

## Memory

Everything that crosses the boundary is allocated with `common_alloc` and freed with
`common_dealloc`. `common_alloc_alive_count` reports the number of live allocations.

1. Values the library returns belong to the caller, who frees them with `common_dealloc`.
2. Values a host callback returns to the library belong to the library, which frees them.
   They must come from `common_alloc`. A pointer the allocator doesn't know is logged and
   left alone.
3. Strings the library passes *into* a callback are only valid during that call.

## XML safety

Scripts are untrusted input. The library never loads anything from outside the archive: no
external entities, DTDs, schemas or network resources. Internal entities still expand, as
in the .NET build, up to .NET's limit of 10 million characters.

## validate_fomod

`validate_fomod` is declared in `FomodValidator.h`.

```c
return_value_json *validate_fomod(param_json *p_mod_archive_file_list,
                                  param_json *p_stop_patterns,   /* may be NULL */
                                  param_string *p_script_path);  /* folder files are read from */
```

Files are read the same way `install` reads the script: through the file system callbacks
when they're set, otherwise from disk under `p_script_path`. The result is the JSON report
that `fomod-tool validate --json` prints:

```json
{"valid":false,"loadable":true,"scriptPath":"fomod\\ModuleConfig.xml","scriptVersion":"5.0",
 "errors":1,"warnings":0,
 "diagnostics":[{"severity":"error","code":"FOMOD020","message":"...","file":"fomod\\ModuleConfig.xml","line":37,"column":0}]}
```

`severity` is `error`, `warning` or `info`. The codes are listed on the [[fomod-tool]] page.
