# UWP Application

This folder is the single source location for the When to Eat application. Open [when-to-eat.sln](when-to-eat.sln) on Windows to work with its project, XAML interface, application manifest, assets, and bundled ATID UWP libraries.

The project files, application resources, and libraries came from the archived `RealApp` project. The application source uses the previously published implementation, including food category and token color enums, formatted dates, and the matching XAML bindings. Earlier versions remain available in Git history and the local source archive.

## Contents

| Path | Purpose |
| --- | --- |
| [when-to-eat.sln](when-to-eat.sln) | Visual Studio solution, renamed from `testApp.sln` |
| [RFID_Refri.csproj](RFID_Refri.csproj) | UWP project and dependency references |
| [MainPage.xaml](MainPage.xaml) | Food tracking and reader controls |
| [ReaderViewModel.cs](ReaderViewModel.cs) | Reader connection, sample tokens, timers, and active containers |
| [Package.appxmanifest](Package.appxmanifest) | Application identity, assets, and serial port capability |
| `Assets/` and `Properties/` | Application resources and runtime configuration |
| `lib/` | Eight ATID UWP assemblies referenced by the project |
| [predefined.csv](predefined.csv) | Original sample CSV; the current view model does not load it |

## Windows Setup

1. Install Visual Studio with UWP development support and the Windows SDK specified by the project, `10.0.22621.0`. The project's minimum target version is `10.0.16299.0`.
2. Open [when-to-eat.sln](when-to-eat.sln). Allow NuGet to restore `Microsoft.NETCore.UniversalWindowsPlatform` version `6.1.7`.
3. Select **Debug / x86** to start. The imported solution's **Release / x86** configuration also maps to **Debug / x86**, as it did in the archive. Change that mapping in Configuration Manager before producing a release build.
4. To deploy a signed package, create a local test certificate in the project's signing settings, enable package signing, and ensure its subject matches the manifest's publisher. The archive's temporary signing key is excluded, and package signing defaults to disabled.
5. Connect the ATID ATD100 reader through its virtual COM port. Update `COM6` and the sample RFID identifiers in [ReaderViewModel.cs](ReaderViewModel.cs) to match your setup.
6. Run the app, select **ATD100**, and use **Connect → Inventory6c** to connect and scan.

## Implementation Notes

- The application interface and source comments retain their original language. Newly written repository documentation is in English.
- Twelve sample tokens and demonstration storage durations are hardcoded in the view model. The active list is held in memory.
- Food categories and token colors use enums. The storage duration is selected by food category, and dates are formatted as `yyyy-MM-dd`.
- The interface and connection code both target the ATD100 reader.
- Barcode callback handling remains unimplemented.
- The Windows application and reader hardware have not been executed or tested on the macOS import host.

See the [archive import record](../docs/archive-import.md) for source provenance and omitted files, or return to the [project README](../README.md).
