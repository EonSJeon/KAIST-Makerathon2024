# Source Archive Import

The source archive imported on December 2, 2026 contains the complete UWP project, its ATID libraries, a Windows reader demo, and early design material. The import adds 45 files from the archive while preserving the existing presentation snapshot in `Code/`.

## Source and Integrity

- Local archive: `local-archives/rfid-refrigerator-source-20261202.zip`.
- Archive SHA-256: `8b3159bc5cb30f79a57eba546f7610e23164405e3dad87f8a5e132c732586249`.
- The archive contains 1,262 files and 10 directory entries, totaling 205,660,281 uncompressed bytes.
- The original ZIP is retained locally and ignored by Git. Its generated files and temporary signing key are not published.

## Organization

| Archive item | Repository destination | Treatment |
| --- | --- | --- |
| `RealApp/` | [app/](../app/) | 32 project files, resources, sample data, and UWP libraries |
| `RealApp/testApp.sln` | [app/when-to-eat.sln](../app/when-to-eat.sln) | Descriptive solution filename; internal project identity preserved |
| `ATIDReaderDemo v2.1.0.0/` | [tools/atid-reader-demo/](../tools/atid-reader-demo/) | Original Windows executable and ten companion DLLs |
| `Figures.pptx` | [RFID system concept figures](../DesignAndPresentation/rfid-system-concept-figures.pptx) | Three-slide early concept deck, preserved unchanged |
| Planning notes document | [RFID refrigerator planning notes](rfid-refrigerator-planning-notes.docx) | Early problem analysis, usage assumptions, and hardware research, preserved unchanged |
| Additional presentation | [Existing concept presentation](../KAIST%20Makerathon%20%282%29.pptx) | Byte-identical duplicate; reused the existing copy |

The imported Office files retain their original Korean contents. Their filenames and the new documentation use English.

## Project Preparation

The temporary PFX signing key and its project references were removed from the published project. Package signing defaults to disabled; create a new local certificate and enable signing when deploying a signed package. The manifest's existing publisher and the application's original identifiers are preserved.

Text project files use LF line endings with trailing whitespace removed. Application behavior and the original solution configuration mappings are preserved. In particular, the solution maps `Release / x86` to the project's `Debug / x86` configuration. See [app/README.md](../app/README.md) before building a release.

The files in `app/` and `Code/` represent different snapshots. Their food category types, token color representations, sample date initialization, interface layout, and reader alert settings differ. The import preserves both versions instead of replacing the existing presentation code.

## Excluded Material

Generated files under `bin/` and `obj/`, Visual Studio `.vs/` state, `RFID_Refri.csproj.user`, and `BundleArtifacts/` records were omitted. The temporary PFX key remains only in the local source archive. These paths and local signing certificates are ignored by Git.

## Verification

The ZIP passed its CRC integrity check and was checked for unsafe extraction paths. Imported files were compared with their archive sources; differences are limited to text formatting and the documented package signing configuration. Solution paths, project file references, library dependencies, resources, and documentation links were checked locally.

The UWP app requires the Windows build toolchain and an RFID reader for runtime validation. Neither the application nor the vendor demo was run on the macOS import host.

[Project README](../README.md) · [Application setup](../app/README.md)
