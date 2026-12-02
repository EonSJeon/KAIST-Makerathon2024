# Source Archive Import

The source archive imported on December 2, 2026 contains the UWP project files, ATID libraries, a Windows reader demo, and early design material. Its project files and dependencies are combined with the previously published application implementation in `app/`, the repository's single application source directory.

## Source and Integrity

- Local archive: `local-archives/rfid-refrigerator-source-20261202.zip`.
- Archive SHA-256: `8b3159bc5cb30f79a57eba546f7610e23164405e3dad87f8a5e132c732586249`.
- The archive contains 1,262 files and 10 directory entries, totaling 205,660,281 uncompressed bytes.
- The original ZIP is retained locally and ignored by Git. Its generated files and temporary signing key are not published.

## Organization

| Archive item | Repository destination | Treatment |
| --- | --- | --- |
| `RealApp/` | [app/](../app/) | Project configuration, resources, sample data, and UWP libraries combined with the previously published application source |
| `RealApp/testApp.sln` | [app/when-to-eat.sln](../app/when-to-eat.sln) | Descriptive solution filename; internal project identity preserved |
| `ATIDReaderDemo v2.1.0.0/` | [tools/atid-reader-demo/](../tools/atid-reader-demo/) | Original Windows executable and ten companion DLLs |
| `Figures.pptx` | [RFID system concept figures](../DesignAndPresentation/rfid-system-concept-figures.pptx) | Three-slide early concept deck, preserved unchanged |
| Planning notes document | [RFID refrigerator planning notes](rfid-refrigerator-planning-notes.docx) | Early problem analysis, usage assumptions, and hardware research, preserved unchanged |
| Additional presentation | [Existing concept presentation](../KAIST%20Makerathon%20%282%29.pptx) | Byte-identical duplicate; reused the existing copy |

The imported Office files retain their original Korean contents. Their filenames and the new documentation use English.

## Project Preparation

The temporary PFX signing key and its project references were removed from the published project. Package signing defaults to disabled; create a new local certificate and enable signing when deploying a signed package. The manifest's existing publisher and the application's original identifiers are preserved.

Text project files use LF line endings with trailing whitespace removed. The original solution configuration mappings are preserved. In particular, the solution maps `Release / x86` to the project's `Debug / x86` configuration. See [app/README.md](../app/README.md) before building a release.

The previously published source provides food category and token color enums, date formatting, sample date initialization, the matching XAML layout, and reader alert settings. These files now live in `app/` alongside the recovered project configuration and libraries. The duplicate `Code/` directory and an empty converter source file were removed. The actual remaining-days converter is defined in [ReaderViewModel.cs](../app/ReaderViewModel.cs).

Old versions can be recovered from Git history or the local ZIP without keeping a second source tree in the repository. Two legacy reduced photos were also removed because their full-resolution originals are present in the [media catalog](../media/README.md). README previews serve a separate display purpose and are documented in that catalog.

## Excluded Material

Generated files under `bin/` and `obj/`, Visual Studio `.vs/` state, `RFID_Refri.csproj.user`, and `BundleArtifacts/` records were omitted. The temporary PFX key remains only in the local source archive. These paths and local signing certificates are ignored by Git.

## Verification

The ZIP passed its CRC integrity check and was checked for unsafe extraction paths. Recovered resources, libraries, and Office files were compared with their archive sources. The consolidated application source was checked against the previously published implementation. Solution paths, project file references, XAML converters and bindings, library dependencies, resources, and documentation links were checked locally. Duplicate checks cover exact file contents and normalized text, so line endings and whitespace cannot hide another source copy.

The UWP app requires the Windows build toolchain and an RFID reader for runtime validation. Neither the application nor the vendor demo was run on the macOS import host.

[Project README](../README.md) · [Application setup](../app/README.md)
