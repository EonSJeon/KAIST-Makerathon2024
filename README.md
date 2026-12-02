# When to Eat

**Know What's in Your Fridge — a food storage tracking prototype with reusable RFID tokens**

2024 KAIST Makerathon **Grand Prize · KRW 2,500,000** | Team **The Old Man and Go**

[![Prototype with a refrigerator mockup, RFID token storage box, and food tracking GUI](media/previews/prototype-overview.jpg)](media/photos/prototype/prototype-system-overview-01.jpeg)

[Demo](#demo) · [Application Setup](app/README.md) · [Final Presentation](DesignAndPresentation/when-to-eat-final-presentation.pptx) · [Photo and Video Catalog](media/README.md)

## Overview

When to Eat helps older adults keep track of the food in their refrigerator and how long it has been stored. Reusable RFID tokens with food illustrations attach to containers. A reader in the token storage box works with a desktop interface to show which containers are in use and how many storage days remain.

We built and demonstrated a refrigerator mockup, illustrated tokens and attachments, an RFID reader setup, and a Windows food tracking GUI at the makerathon.

## How It Works

1. **Choose a token.** Take a token matching the food category out of the RFID storage box.
2. **Attach it to a container.** Once the token is no longer detected in the box, the container appears in the active list and its storage timer starts.
3. **Check and return.** Check the remaining days on the screen. After using the food, return the token to the box to remove it from the active list and prepare it for reuse.

### Token Attachments

| Lid attachment | Container-side attachment |
| :---: | :---: |
| [<img src="media/previews/token-lid-attachment.jpg" alt="Vegetable token attached to a food container lid" width="300">](media/photos/attachments/vegetable-token-on-container-lid-01.jpeg) | [<img src="media/previews/token-side-attachment.jpg" alt="Meat token attached to the side of an acrylic container" width="300">](media/photos/attachments/meat-token-on-container-side-01.jpeg) |

The presentation proposes a silicone cover attachment for different container shapes and a magnetic attachment for containers. Food illustrations identify the category, while border colors help distinguish tokens.

## Demo

### RFID Reader and Food Tracking Interface

The GIF below previews the approximately 12-second portrait demo. Click it to open the original MOV with audio.

[<img src="media/previews/rfid-reader-and-gui-demo.gif" alt="Demo panning from the RFID token storage box to the food list on a laptop" width="300">](media/videos/demo/rfid-reader-and-gui-demo.mov)

[Original demo](media/videos/demo/rfid-reader-and-gui-demo.mov) · [Early food list update test](media/videos/demo/food-list-update-test.mov) · [Event videos](media/README.md#videos)

### Food Tracking GUI

![GUI showing food categories, token colors, purchase dates, discard dates, and remaining days](media/previews/food-tracking-dashboard.png)

*Demo screenshot from the final presentation. The presentation source snapshot in `Code/` has food icon rendering commented out; the archived project in `app/` uses text food categories.*

- Displays the active container count and food list, sorted by remaining days.
- Shows the food category, token color, start date, scheduled discard date, and remaining days.
- Uses **red for overdue items, yellow for 0–2 days remaining, and green for 3 or more days remaining**. These status colors are separate from the token border colors.
- Displays the reader connection, operation, and battery status.

## Team and Award

[![Four team members with the completed prototype and Grand Prize board](media/previews/team-grand-prize.jpg)](media/photos/awards/team-with-prototype-landscape.jpeg)

| Team member | Role |
| --- | --- |
| Sangeon Jeon | Team leader |
| Sehyeon Kim | Team member |
| Byeongyoung Jeong | Team member |
| Yujin Park | Team member |

We won the Grand Prize at the 2024 KAIST Makerathon. The [original award board photo](media/photos/awards/grand-prize-board.jpeg) shows the prize amount of **KRW 2,500,000**.

## Repository Structure

```text
.
├── app/                          # Complete archived Windows UWP project
│   ├── when-to-eat.sln
│   ├── RFID_Refri.csproj
│   ├── Package.appxmanifest
│   ├── Assets/
│   └── lib/                      # Bundled ATID UWP libraries
├── Code/                         # Presentation source snapshot
├── DesignAndPresentation/        # Final presentation and fabrication drawings
│   ├── when-to-eat-final-presentation.pptx
│   ├── rfid-system-concept-figures.pptx
│   ├── TokenDesign.pdf
│   └── Model Refrigerator Lasar Cutting View.pdf
├── docs/
│   ├── archive-import.md         # Import provenance and version differences
│   └── rfid-refrigerator-planning-notes.docx
├── tools/
│   └── atid-reader-demo/          # Original Windows reader diagnostic demo
├── media/
│   ├── README.md                 # Source names, current paths, and descriptions
│   ├── photos/                   # 26 original photos
│   │   ├── development/
│   │   ├── tokens/
│   │   ├── attachments/
│   │   ├── prototype/
│   │   ├── awards/
│   │   └── event/
│   ├── videos/                   # 4 original videos
│   │   ├── demo/
│   │   └── event/
│   └── previews/                 # README photos, GIF, and GUI image
├── KAIST Makerathon.pptx          # Early concept presentation
├── KAIST Makerathon (2).pptx      # Additional planning presentation
└── KAIST Makerathon.pdf           # Planning document
```

| Resource | Contents |
| --- | --- |
| [Final presentation](DesignAndPresentation/when-to-eat-final-presentation.pptx) | Problem, user workflow, implementation, and future plans |
| [Application setup](app/README.md) | Complete UWP project, dependencies, and Windows setup |
| [Token design](DesignAndPresentation/TokenDesign.pdf) | Token fabrication design |
| [Refrigerator mockup drawing](DesignAndPresentation/Model%20Refrigerator%20Lasar%20Cutting%20View.pdf) | Laser cutting drawing for the mockup |
| [RFID system concept figures](DesignAndPresentation/rfid-system-concept-figures.pptx) | Early layouts of the RFID reader and tagged containers |
| [Planning notes](docs/rfid-refrigerator-planning-notes.docx) | Early problem analysis, usage assumptions, and hardware research |
| [Archive import record](docs/archive-import.md) | Imported files, excluded build output, and source version differences |
| [Photo and video catalog](media/README.md) | Media grouped by scene, with source names and descriptions |

## Software and Setup

The GUI uses **Windows UWP, C#, and XAML**, communicating with an **ATID ATD100 UHF RFID reader** through a virtual COM port. The recovered project in [app/](app/README.md) includes the solution, project file, manifest, application resources, and eight referenced ATID UWP assemblies. Its interface is defined in [MainPage.xaml](app/MainPage.xaml), with token state and food list management in [ReaderViewModel.cs](app/ReaderViewModel.cs).

The original [Code/](Code/) files remain available as the presentation snapshot. They differ from the recovered application; use each version's XAML and view model together. The [import record](docs/archive-import.md) describes the differences and the imported design documents. Original Office documents and application strings retain their source language; repository documentation is in English.

1. On Windows, install Visual Studio with UWP development support and Windows SDK `10.0.22621.0`.
2. Open [app/when-to-eat.sln](app/when-to-eat.sln), restore the referenced NuGet package, and select **Debug / x86**.
3. For signed deployment, create a local test certificate and enable package signing as described in the [application setup guide](app/README.md#windows-setup). The archived signing key is excluded from Git.
4. Connect the reader and identify its COM port. The default is `COM6`; update the port and sample RFID identifiers in the view model to match your hardware.
5. Launch the app and use **Connect → Inventory6c** to connect and start scanning. The imported connection code targets ATD100.

The [ATID Reader Demo](tools/atid-reader-demo/README.md) is also included for Windows reader diagnostics. Building and running the UWP application requires Windows; runtime behavior was not verified during the archive import on macOS.

### Current Implementation Scope

Both source snapshots use 12 sample tokens and fixed storage durations for demonstration. The list is managed in memory; database persistence is not included. The barcode decoding callback is unimplemented. The [application notes](app/README.md#snapshot-notes) also describe the archived date-column labels and device selector behavior.

**Refrigerator alerts, a mobile app or widget, and additional token types** are future plans described in the presentation.
