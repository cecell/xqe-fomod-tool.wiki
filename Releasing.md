A release is built, tested, published to GitHub and uploaded to Nexus Mods by
`.github/workflows/release.yml`, in one run. Nothing is built or uploaded by hand. Every
release has both a Windows build and a Linux build.

## Steps

1. Set the version in `CMakeLists.txt`: `project(xqe_fomod_tool VERSION x.y ...)`. Everything
   else that carries the version is generated from it.
2. Make sure the Build workflow is green on the commit you'll tag.
3. Write the release notes in Markdown: a `# title` line, a one-sentence summary line, then
   `## ` sections with bullets.
4. Make an annotated tag whose message is those notes, and push it. The tag must be `v` plus
   the exact version, and `--cleanup=verbatim` keeps the `#` lines:

   ```
   git tag -a v1.0 --cleanup=verbatim -F notes.md
   git push origin v1.0
   ```

To rehearse first, run the workflow by hand (Actions > Release > Run workflow). A rehearsal
does everything up to publishing, with placeholder notes. It doesn't create a GitHub release,
and its Nexus uploads are dry runs that print what they would do.

## What the run does

| job | what |
|---|---|
| `version` | checks the tag against `CMakeLists.txt`, checks the tag is annotated, and takes the release notes from its message |
| `windows` | builds with MSVC 14.44 on `windows-2025`, runs every test and check, and packages `xqe-fomod-tool-<version>-windows-x64.zip` |
| `linux` | builds with GCC 13 on `ubuntu-24.04`, runs the same checks, and packages `xqe-fomod-tool-<version>-linux-x64.zip` |
| `package` | puts both platforms together, writes `SHA256SUMS.txt`, signs the build provenance, scans both zips on VirusTotal and adds the results to the release notes |
| `publish` | checks the hashes, creates the GitHub release with every file, and uploads each zip to its own file on Nexus Mods |

The files released and uploaded are the ones the run built and hashed, unchanged. A VirusTotal
detection doesn't stop a release, because unsigned binaries draw machine-learning false
positives; the results are in the release notes.

Re-running a tag's release is safe. An existing GitHub release is left alone, and a version
already on a Nexus file isn't uploaded again.

## What's in each zip

1. The library: `ModInstaller.Native.dll` + `.lib`, or `ModInstaller.Native.so`.
2. `fomod-tool`. On Linux the zip keeps its executable bit.
3. Both headers: `ModInstaller.Native.h` and `FomodValidator.h`.
4. `README.md` and `LICENSE`.
5. `THIRD_PARTY_NOTICES.md` and `LICENSES/`, with the license of every library linked in. Both
   are generated when packaging.

The GitHub release also carries each platform's library and `fomod-tool` as loose files.

## Nexus Mods

The mod is 201758 on `skyrimspecialedition`. Windows and Linux are two separate files on the
page, each with its own version history:

| platform | file name on Nexus |
|---|---|
| Windows | `xQE FOMOD Tool (Windows)` |
| Linux | `xQE FOMOD Tool (Linux)` |

`tools/nexus_release.py` does the upload, and it finds the files by these names, so don't
rename them.

1. A platform's first release creates its file. Later releases add a version to it and move the
   previous one to Old files.
2. The file note is the release's summary line plus the zip's SHA-256.
3. The changelog, made from the release notes, is added once per version and shared by both
   files.
4. The page's version follows the latest upload. The page's own text is never touched.

## Secrets

These are set in the repository's Actions secrets:

| secret | used for |
|---|---|
| `NEXUS_API_KEY` | the Nexus uploads; without it, `publish` fails at the upload steps |
| `VIRUSTOTAL_API_KEY` | the scan; without it, the scan is skipped and the notes say so |
