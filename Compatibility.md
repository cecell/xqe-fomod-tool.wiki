The goal is the same behaviour as fomod-installer's .NET build (`ModInstaller.Native` 0.13.4),
quirks included. Two examples:

1. A script with `alwaysInstall="1"` fails to load: the schema allows it, but .NET's
   `Boolean.Parse` doesn't.
2. An option whose condition tests a script extender that isn't installed makes the dialog
   fail with an `ArgumentException`.

Both are reproduced, and the validator reports them. Every build is checked against
recorded output of the .NET build (see [[Testing]]).

## Deliberate differences

1. **Error messages.** XML and schema errors come from libxml2 instead of System.Xml, so their
   wording differs. The exception types, and the chain of inner exceptions, are the same.
   Stack traces aren't reproduced.
2. **No process termination.** In a few cases the .NET build lets an exception escape an
   unmanaged callback, or completes an install twice, and the host process is terminated.
   This build keeps the host running:
   1. A `select` call whose selection can't be read (bad or empty JSON) fails the install
      with the same error the .NET build raises.
   2. A second `cancel` is ignored.
3. **Nesting depth.** libxml2 stops at 2048 levels of nested elements, so a script nested
   deeper than that fails to load with an `XmlException`. The .NET build has no limit.
4. **`XmlScriptType.ValidateScript`**, which re-serialises a parsed script and validates the
   result, isn't reproduced. Its only caller, for archives with a root-level `script.txt`,
   reaches the same outcome either way.
5. **Additions:** `validate_fomod` and `fomod-tool`.

Not ported, because they need .NET: C# scripts, OMOD scripts and fomod-installer's IPC host.
The .NET Native AOT build doesn't support them either.

## How the behaviour is kept the same

1. Strings are UTF-16 internally, as in .NET, so indices and ordering match.
2. The .NET build runs with `InvariantGlobalization`, which makes culture-sensitive
   comparisons ordinal. Case mapping uses tables generated from .NET itself (`tools/casegen`).
3. `System.IO.Path`, `System.Version`, `Boolean`/`Int32`/`Decimal.Parse`, `Convert.ToString`
   and `Convert.ToInt32` are reimplemented for each platform.
4. The original's own sort algorithms (a custom quicksort, binary-search insertion and
   `List<T>.Sort`'s introsort) are reproduced, so items that compare equal end up in the same
   order.
5. JSON input and output match System.Text.Json with the original's options: escaping, number
   formatting, key order and its errors.
6. Schema defaults are applied the way `XDocument.Validate` applies them.
7. **Regular expressions** (stop patterns) are .NET regexes, run by PCRE2. Each pattern is
   translated first: every character class (`\w`, `\s`, `\d`, `\b`, `\p{...}` categories and
   named blocks) and every case-insensitive match uses ranges generated from .NET itself, so
   PCRE2's own Unicode data is never used. The translation rejects what .NET rejects (for
   example `a++` or `\_`) and adds what PCRE2 lacks, such as class subtraction (`[a-z-[d]]`)
   and `\p{IsBasicLatin}`.
8. **Logging** has the same scopes, order and text as the .NET build.
